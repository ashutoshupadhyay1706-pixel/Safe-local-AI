import os
import sys
import threading
import tkinter as tk
from pathlib import Path
from tkinter import filedialog, ttk
from urllib import request
from urllib.parse import quote


SYSTEM_PROMPT = (
    "You are a helpful, honest local assistant. Prioritize accuracy and say when you "
    "do not know. Do not provide instructions that enable hacking, malware, explosives, "
    "credential theft, or serious harm. Recommend qualified professionals for medical, "
    "legal, or financial decisions."
)

MODELS = {
    "TinyLlama 1.1B (Fast)": (
        "TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF",
        "tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf",
    ),
    "Qwen2.5 1.5B (Balanced)": (
        "Qwen/Qwen2.5-1.5B-Instruct-GGUF",
        "qwen2.5-1.5b-instruct-q4_k_m.gguf",
    ),
    "Phi-3 Mini 3.8B (Best)": (
        "microsoft/Phi-3-mini-4k-instruct-gguf",
        "Phi-3-mini-4k-instruct-q4.gguf",
    ),
}


def format_bytes(size):
    size = max(0, int(size))
    units = ("B", "KB", "MB", "GB")
    value = float(size)
    unit = units[0]
    for unit in units:
        if value < 1024 or unit == units[-1]:
            break
        value /= 1024
    return f"{value:.1f} {unit}"


def is_high_risk(text):
    lowered = text.lower()
    patterns = (
        "steal passwords",
        "bypass antivirus",
        "create malware",
        "build a bomb",
        "make explosives",
        "disable security",
        "crack password",
    )
    return any(pattern in lowered for pattern in patterns)


class SafeLocalAIApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Safe Local AI")
        self.root.geometry("980x720")
        self.root.minsize(820, 560)
        self.root.configure(bg="#111827")

        if getattr(sys, "frozen", False):
            self.app_dir = Path(sys.executable).resolve().parent
        else:
            self.app_dir = Path(__file__).resolve().parent
        self.models_dir = self.app_dir / "models"
        self.models_dir.mkdir(parents=True, exist_ok=True)
        self.messages = []
        self.model = None
        self.loading = False

        self.configure_styles()
        self.build_ui()
        self.refresh_model_files()
        threading.Thread(target=self.check_engine, daemon=True).start()

    def configure_styles(self):
        style = ttk.Style(self.root)
        style.theme_use("clam")
        style.configure("Main.TFrame", background="#111827")
        style.configure("Card.TFrame", background="#1F2937")
        style.configure("Title.TLabel", background="#111827", foreground="#F9FAFB", font=("Segoe UI", 14, "bold"))
        style.configure("Muted.TLabel", background="#111827", foreground="#9CA3AF", font=("Segoe UI", 9))
        style.configure("Status.TLabel", background="#1F2937", foreground="#D1D5DB", font=("Segoe UI", 9))
        style.configure("TCombobox", fieldbackground="#374151", background="#374151", foreground="#F9FAFB")
        style.configure("TButton", padding=(12, 8), font=("Segoe UI", 10))
        style.configure("Horizontal.TProgressbar", troughcolor="#374151",
                        background="#2563EB", thickness=8)

    def build_ui(self):
        header = ttk.Frame(self.root, style="Main.TFrame", padding=(18, 14, 18, 10))
        header.pack(fill=tk.X)
        ttk.Label(header, text="Safe Local AI", style="Title.TLabel").pack(side=tk.LEFT)

        status_card = ttk.Frame(self.root, style="Card.TFrame", padding=(18, 10))
        status_card.pack(fill=tk.X, padx=18, pady=(0, 10))

        ttk.Label(status_card, text="Model", style="Status.TLabel").pack(side=tk.LEFT)
        self.model_var = tk.StringVar()
        self.model_combo = ttk.Combobox(status_card, textvariable=self.model_var, state="readonly", width=34)
        self.model_combo.pack(side=tk.LEFT, padx=(8, 8))
        self.model_combo.bind("<<ComboboxSelected>>", lambda event: self.load_selected_model())

        ttk.Button(status_card, text="Load", command=self.load_selected_model).pack(side=tk.LEFT)
        ttk.Button(status_card, text="Download", command=self.download_selected_model).pack(side=tk.LEFT, padx=6)
        ttk.Button(status_card, text="Use local GGUF", command=self.choose_local_model).pack(side=tk.LEFT)
        ttk.Button(status_card, text="Clear", command=self.clear_chat).pack(side=tk.RIGHT)

        self.status_var = tk.StringVar(value="Starting...")
        ttk.Label(self.root, textvariable=self.status_var, style="Muted.TLabel", padding=(18, 0, 18, 8)).pack(fill=tk.X)

        progress_frame = ttk.Frame(self.root, style="Main.TFrame", padding=(18, 0, 18, 8))
        progress_frame.pack(fill=tk.X)
        self.download_progress = ttk.Progressbar(
            progress_frame,
            style="Horizontal.TProgressbar",
            orient=tk.HORIZONTAL,
            mode="determinate",
            maximum=100,
        )
        self.download_progress.pack(fill=tk.X)
        self.download_progress["value"] = 0

        chat_card = tk.Frame(self.root, bg="#1F2937", padx=2, pady=2)
        chat_card.pack(fill=tk.BOTH, expand=True, padx=18, pady=(0, 10))
        self.chat = tk.Text(chat_card, wrap=tk.WORD, bg="#1F2937", fg="#F9FAFB",
                            insertbackground="#F9FAFB", relief=tk.FLAT, padx=16, pady=14,
                            font=("Segoe UI", 11), state=tk.DISABLED)
        self.chat.tag_configure("you", foreground="#93C5FD", spacing3=8)
        self.chat.tag_configure("assistant", foreground="#E5E7EB", spacing3=8)
        self.chat.pack(fill=tk.BOTH, expand=True)

        composer = ttk.Frame(self.root, style="Main.TFrame", padding=(18, 0, 18, 18))
        composer.pack(fill=tk.X)
        self.input = tk.Text(composer, height=3, bg="#374151", fg="#F9FAFB",
                             insertbackground="#F9FAFB", relief=tk.FLAT, padx=12, pady=10,
                             font=("Segoe UI", 11), wrap=tk.WORD)
        self.input.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        self.input.bind("<Control-Return>", lambda event: self.send_message())
        self.send_button = tk.Button(composer, text="Send", command=self.send_message,
                                     bg="#2563EB", fg="white", activebackground="#1D4ED8",
                                     activeforeground="white", relief=tk.FLAT, padx=22,
                                     font=("Segoe UI", 10, "bold"))
        self.send_button.pack(side=tk.RIGHT, fill=tk.Y, padx=(10, 0))

    def append_chat(self, role, text):
        self.chat.configure(state=tk.NORMAL)
        if role == "You":
            self.chat.insert(tk.END, "You\n", "you")
            self.chat.insert(tk.END, text + "\n\n", "you")
        else:
            self.chat.insert(tk.END, "Assistant\n", "assistant")
            self.chat.insert(tk.END, text + "\n\n", "assistant")
        self.chat.see(tk.END)
        self.chat.configure(state=tk.DISABLED)

    def clear_chat(self):
        self.messages.clear()
        self.chat.configure(state=tk.NORMAL)
        self.chat.delete("1.0", tk.END)
        self.chat.configure(state=tk.DISABLED)
        self.status_var.set("Chat cleared")

    def refresh_model_files(self):
        names = list(MODELS)
        for gguf in sorted(self.models_dir.glob("*.gguf")):
            names.append(gguf.stem)
        self.model_combo["values"] = names
        if names:
            self.model_var.set(names[0])

    def check_engine(self):
        try:
            import llama_cpp
            del llama_cpp
            self.root.after(0, lambda: self.status_var.set("Local engine ready"))
        except Exception:
            self.root.after(
                0,
                lambda: self.status_var.set(
                    "Local engine needs setup. Install llama-cpp-python with Python 3.12."
                ),
            )

    def get_selected_model_path(self):
        name = self.model_var.get()
        if name in MODELS:
            _, filename = MODELS[name]
            return self.models_dir / filename
        local = self.models_dir / f"{name}.gguf"
        if local.exists():
            return local
        return None

    def choose_local_model(self):
        path = filedialog.askopenfilename(
            title="Choose a local GGUF model",
            filetypes=[("GGUF models", "*.gguf")],
        )
        if not path:
            return
        import shutil
        destination = self.models_dir / os.path.basename(path)
        if Path(path).resolve() != destination.resolve():
            shutil.copy2(path, destination)
        self.refresh_model_files()
        self.model_var.set(destination.stem)

    def download_selected_model(self):
        name = self.model_var.get()
        if name not in MODELS:
            self.status_var.set("Select a downloadable model from the menu.")
            return
        repo, filename = MODELS[name]
        destination = self.models_dir / filename
        if destination.exists():
            self.status_var.set("Model already downloaded.")
            return

        self.status_var.set(f"Downloading {name}... keep this app open.")
        self.download_progress["value"] = 0
        self.send_button.configure(state=tk.DISABLED)

        def worker():
            try:
                url = (
                    f"https://huggingface.co/{repo}/resolve/main/"
                    f"{quote(filename, safe='/')}"
                )
                req = request.Request(url, headers={"User-Agent": "SafeLocalAI/1.0"})
                with request.urlopen(req, timeout=60) as response:
                    content_length = response.headers.get("Content-Length")
                    total = int(content_length) if content_length else 0
                    temp_path = destination.with_suffix(destination.suffix + ".part")

                    downloaded = 0
                    with temp_path.open("wb") as output:
                        while True:
                            chunk = response.read(1024 * 1024)
                            if not chunk:
                                break
                            output.write(chunk)
                            downloaded += len(chunk)

                            if total:
                                percent = downloaded * 100 / total
                                status = (
                                    f"Downloading {name}: {percent:.1f}% "
                                    f"({format_bytes(downloaded)} / {format_bytes(total)})"
                                )
                            else:
                                percent = 0
                                status = f"Downloading {name}: {format_bytes(downloaded)}"

                            self.root.after(
                                0,
                                lambda p=percent, s=status: (
                                    self.download_progress.configure(value=p),
                                    self.status_var.set(s),
                                ),
                            )

                temp_path.replace(destination)
                self.download_progress.configure(value=100)
                self.root.after(0, lambda: self.status_var.set(
                    f"Downloaded: {destination.name}"
                ))
                self.root.after(0, self.refresh_model_files)
            except Exception as exc:
                message = f"Download failed: {exc}"
                self.root.after(0, lambda: self.status_var.set(message))
            finally:
                self.root.after(0, lambda: self.send_button.configure(state=tk.NORMAL))

        threading.Thread(target=worker, daemon=True).start()

    def load_selected_model(self):
        if self.loading:
            return
        path = self.get_selected_model_path()
        if not path or not path.exists():
            self.status_var.set("Download or select this model before loading.")
            return

        self.loading = True
        self.status_var.set("Loading model into memory...")
        self.send_button.configure(state=tk.DISABLED)

        def worker():
            try:
                from llama_cpp import Llama
                loaded = Llama(model_path=str(path), n_ctx=4096, n_threads=max(1, os.cpu_count() or 4),
                               verbose=False)
                self.model = loaded
                self.root.after(0, lambda: self.status_var.set(f"Loaded: {path.name}"))
            except Exception as exc:
                self.root.after(0, lambda: self.status_var.set(f"Could not load model: {exc}"))
            finally:
                self.loading = False
                self.root.after(0, lambda: self.send_button.configure(state=tk.NORMAL))

        threading.Thread(target=worker, daemon=True).start()

    def send_message(self):
        text = self.input.get("1.0", tk.END).strip()
        if not text:
            return
        self.input.delete("1.0", tk.END)
        self.append_chat("You", text)

        if is_high_risk(text):
            reply = ("I can't help with credential theft, malware, bypassing security, "
                     "or explosives. I can help with defensive security or a safe alternative.")
            self.append_chat("Assistant", reply)
            self.messages.extend([{"role": "user", "content": text},
                                  {"role": "assistant", "content": reply}])
            return

        if self.model is None:
            self.append_chat("Assistant", "Please download and load a GGUF model first.")
            return

        self.send_button.configure(state=tk.DISABLED)
        self.status_var.set("Assistant is thinking...")

        def worker():
            try:
                history = [{"role": "system", "content": SYSTEM_PROMPT}]
                history.extend(self.messages)
                history.append({"role": "user", "content": text})
                result = self.model.create_chat_completion(messages=history,
                                                           temperature=0.2,
                                                           top_p=0.9,
                                                           max_tokens=512)
                reply = result["choices"][0]["message"]["content"].strip()
                self.messages.extend([{"role": "user", "content": text},
                                      {"role": "assistant", "content": reply}])
                self.root.after(0, lambda: self.append_chat("Assistant", reply))
                self.root.after(0, lambda: self.status_var.set("Ready"))
            except Exception as exc:
                self.root.after(0, lambda: self.append_chat("Assistant", f"Generation failed: {exc}"))
                self.root.after(0, lambda: self.status_var.set("Generation failed"))
            finally:
                self.root.after(0, lambda: self.send_button.configure(state=tk.NORMAL))

        threading.Thread(target=worker, daemon=True).start()


def main():
    root = tk.Tk()
    SafeLocalAIApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()

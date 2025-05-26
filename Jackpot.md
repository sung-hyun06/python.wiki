# Jackpot 만들기
```py
import tkinter as tk
import random

class JackpotGame:
    def __init__(self, root):
        self.root = root
        self.root.title("문자 잭팟 머신")

        self.symbols = ['🍒', '🔔', '⭐', '🍋', '💎', '7️⃣']
        self.jackpot = ['7️⃣', '7️⃣', '7️⃣']

        self.money = 10000
        self.cost_per_spin = 100

        self.label = tk.Label(root, text="문자 슬롯 머신!", font=("Arial", 18))
        self.label.pack(pady=10)

        self.result_label = tk.Label(root, text="▶ ▶ ▶", font=("Arial", 32))
        self.result_label.pack(pady=20)

        self.money_label = tk.Label(root, text=f"보유 금액: {self.money}원", font=("Arial", 14))
        self.money_label.pack(pady=5)

        self.button = tk.Button(root, text="돌리기 (-100원)", command=self.start_spin, font=("Arial", 14))
        self.button.pack(pady=20)

        self.message_label = tk.Label(root, text="", font=("Arial", 12))
        self.message_label.pack(pady=10)

        self.spinning = False
        self.spin_frames = 20  # 돌아가는 프레임 수
        self.current_frame = 0

    def start_spin(self):
        if self.spinning:
            return
        if self.money < self.cost_per_spin:
            self.message_label.config(text="💸 돈이 부족합니다. 게임 종료!")
            self.button.config(state="disabled")
            return

        self.money -= self.cost_per_spin
        self.money_label.config(text=f"보유 금액: {self.money}원")
        self.message_label.config(text="")
        self.button.config(state="disabled")

        self.spinning = True
        self.current_frame = 0
        self.animate_spin()

    def animate_spin(self):
        if self.current_frame < self.spin_frames:
            # 빠르게 바뀌는 화면처럼 보여줌
            result = [random.choice(self.symbols) for _ in range(3)]
            self.result_label.config(text=" ".join(result))
            self.current_frame += 1
            self.root.after(50, self.animate_spin)  # 50ms마다 업데이트
        else:
            self.finalize_spin()

    def finalize_spin(self):
        result = [random.choice(self.symbols) for _ in range(3)]
        self.result_label.config(text=" ".join(result))
        if result == self.jackpot:
            self.message_label.config(text="🎉 축하합니다! ★잭팟★")
            self.button.config(state="disabled")
        else:
            self.message_label.config(text="다시 시도해보세요!")
            if self.money >= self.cost_per_spin:
                self.button.config(state="normal")
        self.spinning = False

root = tk.Tk()
game = JackpotGame(root)
root.mainloop()
```
# Jackpot 만들기
```py
# 플레이어가 직접 타이밍 정해서 돌리기기
import tkinter as tk
import random

class SlotMachineGame:
    def __init__(self, root):
        self.root = root
        self.root.title("🎰 슬롯머신 게임")

        self.symbols = ['🍒', '🔔', '⭐', '🍋', '💎', '7️']
        self.total_score = 0
        self.round = 0
        self.max_rounds = 10

        # 제목
        tk.Label(root, text="슬롯머신 게임", font=("Arial", 18)).pack(pady=10)

        # 릴 프레임
        self.reel_frame = tk.Frame(root)
        self.reel_frame.pack(pady=20)

        self.reels = []
        for _ in range(3):
            lbl = tk.Label(self.reel_frame, text="❔", font=("Arial", 36), width=2)
            lbl.pack(side="left", padx=10)
            self.reels.append(lbl)

        # 점수 및 상태 표시
        self.score_label = tk.Label(root, text="총 점수: 0", font=("Arial", 14))
        self.score_label.pack()

        self.round_label = tk.Label(root, text="현재 회차: 0 / 10", font=("Arial", 14))
        self.round_label.pack()

        self.message_label = tk.Label(root, text="", font=("Arial", 12))
        self.message_label.pack(pady=10)

        # 버튼
        self.spin_button = tk.Button(root, text="돌리기", command=self.play_round, font=("Arial", 14))
        self.spin_button.pack(pady=20)

    def play_round(self):
        if self.round >= self.max_rounds:
            self.message_label.config(text=f"게임 종료! 최종 점수: {self.total_score}")
            self.spin_button.config(state="disabled")
            return

        self.round += 1
        self.round_label.config(text=f"현재 회차: {self.round} / 10")

        # 릴 심볼 무작위 선택
        symbols = [random.choice(self.symbols) for _ in range(3)]
        for i in range(3):
            self.reels[i].config(text=symbols[i])

        # 점수 계산
        score, msg = self.calculate_score(symbols)
        self.total_score += score
        self.score_label.config(text=f"총 점수: {self.total_score}")
        self.message_label.config(text=msg)

        if self.round >= self.max_rounds:
            self.message_label.config(text=f"게임 종료! 최종 점수: {self.total_score}")
            self.spin_button.config(state="disabled")

    def calculate_score(self, symbols):
        s1, s2, s3 = symbols

        if s1 == s2 == s3:
            if s1 == '7️':
                return 100, "🎰 잭팟! 축하합니다! 행운이 항상상 당신과 함께하기를" # 777이 나온경우
            return 10, "3개 일치! 10점 획득! 당신 운이 굉장히 좋은데요!" # 같은 그림이 3개인 경우
        elif s1 == s2 or s1 == s3 or s2 == s3:
            return 3, "😊 2개 일치! 3점 획득! 조금 아쉽지만 좋은 결과에요!" # 같은 그림이 2개인 경우
        else:
            return 0, "🙁 앗! 아쉽지만 다음 기회가 있으니까요요!" # 같은 그림이 없는 경우

# 실행
if __name__ == "__main__":
    root = tk.Tk()
    game = SlotMachineGame(root)
    root.mainloop()
```
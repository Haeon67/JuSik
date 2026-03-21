# JuSik
import json
from datetime import datetime

def get_tier_info(points):
    # 1000점 이상: 최종 보스
    if points >= 1000:
        return "🐐 GOAT딕유저", "신계에 도달한 존재 (압도적 감사)"
    # 400점 이상: 마스터
    elif points >= 400:
        return "👑 딕 마스터", "이 구역의 지배자입니다."
    # 300 ~ 399: 프로
    elif points >= 300:
        return "💎 딕 프로", "당신은 딕프로에요"
    # 200 ~ 299: 절반의 길 (요청하신 문구)
    elif points >= 200:
        return "⚔️ 딕 워리어", "당신은 딕 고수의 길을 절반정도 밟았어요"
    # 100 ~ 199: 러너
    elif points >= 100:
        return "🏃 딕 러너", "이제 막 걸음마를 뗐네요."
    # 0 ~ 99: 쪼렙 (요청하신 문구)
    else:
        return "💩 딕 뉴비", "쪼렙이시군요 ㅋ"

def make_progress_bar(points):
    # 400점 만점 기준 진행바 (최대 10칸)
    filled = min(int(points / 40), 10)
    bar = "▰" * filled + "▱" * (10 - filled)
    percent = min(int((points / 400) * 100), 100)
    return f"`{bar}` ({percent}%)"

# 1. 데이터 불러오기 (data.json 파일 읽기)
try:
    with open('data.json', 'r', encoding='utf-8') as f:
        users = json.load(f)
except FileNotFoundError:
    users = []

# 2. 점수 높은 순으로 정렬
users.sort(key=lambda x: x['points'], reverse=True)

# 3. README 내용 생성
now = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
content = f"# 🏆 딕 고수 공식 랭킹판\n\n"
content += f"> **실시간 업데이트 중** (마지막 갱신: {now})\n\n"
content += "| 순위 | 이름 | 포인트 | 400점 달성도 | 티어 | 상태 메시지 |\n"
content += "| :---: | :--- | :---: | :--- | :--- | :--- |\n"

for i, user in enumerate(users, 1):
    tier, msg = get_tier_info(user['points'])
    prog_bar = make_progress_bar(user['points'])
    
    # 상위 3명에게 메달 부여
    rank_display = i
    if i == 1: rank_display = "🥇"
    elif i == 2: rank_display = "🥈"
    elif i == 3: rank_display = "🥉"
    
    content += f"| {rank_display} | **{user['name']}** | {user['points']} | {prog_bar} | {tier} | {msg} |\n"

content += "\n---\n"
content += "### 💡 랭킹 올리는 법\n"
content += "1. 관리자에게 점수를 조공한다.\n"
content += "2. `data.json`의 수치가 바뀌면 봇이 자동으로 갱신한다.\n"

# 4. README.md 파일로 저장
with open('README.md', 'w', encoding='utf-8') as f:
    f.write(content)

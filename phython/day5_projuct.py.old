# # 인공지능과 플레이하는 게임 만들기: 프로젝트

# ## 1. Setup

# - 필요한 패키지들을 모두 불러옵니다.

import json
import random
import urllib.request
import shutil
import subprocess
import tempfile

# - 규칙 문서와 제시어 데이터를 다운로드합니다.

# 제시어 데이터 다운로드
urllib.request.urlretrieve(
    "https://docs.google.com/uc?export=download&id=1V1EtHJ3ZXMU2tWE0BBwX4ZlgmhJ3kPlW",
    "words.json"
)

# 규칙 문서 다운로드
urllib.request.urlretrieve(
    "https://docs.google.com/uc?export=download&id=1jUO28TsUaTgFf2kuF3iP_7pREv6Cb8Tm",
    "rules.txt"
)

# - 다운로드한 파일을 변수에 담아 준비합니다.

# 규칙 문서(rules.txt)의 내용을 문자열로 읽어 변수(rules)에 담기
with open("rules.txt", encoding="utf-8") as file:
    rules = file.read()

print(rules)    # 내용 확인


# Q1. 제시어 데이터(words.json)의 내용을 딕셔너리로 읽어 변수(words)에 담기
"""
- open() : 파일을 엽니다.
- encoding="utf-8" : 한글이 깨지지 않도록 합니다.
- as file : 열린 파일을 file이라는 변수로 사용합니다.
- json.load(file) : JSON 파일의 내용을 파이썬 딕셔너리로 읽어옵니다.
- words = : 읽어온 데이터를 words 변수에 저장합니다. 
"""
with open("words.json", encoding="utf-8") as file:
    # [[YOUR CODE]]
    words = json.load(file)  # JSON 파일을 읽어 딕셔너리로 저장합니다.

# 내용 확인
for topic, word_list in words.items():
    print(topic, word_list)


# ## 2. Configuration

# - 작동에 필요한 설정값을 초기화합니다.

# Codex CLI의 기본 모델과 기존 ChatGPT 로그인을 사용합니다.
MAX_LENGTH = 30     # 설명 한 번의 글자 수 제한
ROUNDS = 2          # 설명을 몇 바퀴 도는가

# ## 3. 주제 선택 및 제시어 선정

# - 세 가지 주제 중 하나를 입력(`input()`)받을 때까지 다시 묻고, 주제가 정해지면 그 주제의 제시어 중 하나를 무작위로 선택(`random.choice()`)하는 함수를 만들어 봅시다.
# - 이 함수는 앞에서 준비한 제시어 데이터(`words`)를 입력으로 받습니다.
# - 라이어는 제시어를 모르고 주제만 알고 있으므로, 주제와 제시어를 둘 다 반환합니다.
# - 만든 후에는 테스트도 진행해 보세요.

# Q2. choose_topic(words) 함수를 작성하세요.
"""
- while True → 올바른 주제를 입력할 때까지 반복
- input() → 사용자에게 주제를 입력받음
- if topic in words → 딕셔너리의 키에 해당 주제가 있는지 확인
- words[topic] → 선택한 주제의 리스트를 가져옴
- random.choice() → 리스트에서 무작위로 하나를 선택
- return topic, word → 주제와 제시어를 반환하고 함수 종료
"""
def choose_topic(words):
    while True:
        topic = input("주제를 선택하세요 (1: 동물, 2: 음식, 3: 직업): ")
        if topic == "1":
            topic = "동물"
            break
        elif topic == "2":
            topic = "음식"
            break
        elif topic == "3":
            topic = "직업"
            break
        else:
            print("잘못된 입력입니다. 다시 선택해주세요.")

    word = random.choice(words[topic])
    return topic, word

# 완성된 choose_topic() 함수를 테스트합니다.
topic, word = choose_topic(words)
print(topic, word)

# ## 4. 더미 플레이어 생성

# - 플레이어 클래스를 완성해 봅시다.
# - 이 클래스는 이후 사람 플레이어 클래스와 LLM 플레이어 클래스의 부모 클래스가 됩니다.
# - 이 클래스로 만든 플레이어를 더미 플레이어라고 부릅니다. 더미 플레이어는 게임이 정상 작동하는지 확인하는 데 사용하며, 미리 정해 둔 범위 안의 행동만 합니다.
# - 세 메서드는 모두 첫 번째로 프롬프트(`prompt`)를 받습니다. 더미 플레이어는 프롬프트를 사용하지 않지만, LLM 플레이어가 같은 이름과 같은 입력으로 메서드를 고쳐 쓸 수 있도록 자리를 맞춰 둔 것입니다.

class Player:

    # Q3. Player 클래스의 생성자 메서드 __init__()를 작성하세요.
    """
    - class Player: 플레이어 객체를 만들기 위한 설계도
    - def __init__(self, name): 객체를 생성할 때 자동으로 실행되는 생성자 메서드
    - self: 현재 생성되는 플레이어 객체 자기 자신
    - name: 외부에서 입력받는 플레이어 이름
    - self.name = name: 입력받은 이름을 객체의 속성에 저장
    - self.is_liar = False: 라이어가 아직 선정되지 않았으므로 False로 초기화
    - self.word = "": 제시어가 아직 정해지지 않았으므로 빈 문자열로 초기화
    - self.my_number = 0: 플레이어 순서가 아직 정해지지 않았으므로 0으로 초기화
    """
    # 속성으로 name(플레이어 이름), is_liar(라이어 여부), word(제시어), my_number(플레이어 번호)를 갖도록 합니다.
    # name은 객체를 만들 때 입력으로 받고, 나머지는 False, 빈 문자열, 0으로 시작합니다.
    def __init__(self, name):
        # [[YOUR CODE]]
        # self는 지금 만드는 플레이어를 가리킵니다.
        self.name = name
        self.is_liar = False
        self.word = ""
        self.my_number = 0

    # 제시어를 한 문장으로 설명하는 메서드입니다.
    """
    - describe(): 제시어를 한 문장으로 설명하는 메서드
    - self: 현재 플레이어 객체
    - prompt: AI에게 전달할 지시문으로 더미 플레이어에서는 사용하지 않음
    - sentences: 미리 준비한 설명 문장들을 저장한 리스트
    - random.choice(sentences): 리스트에서 문장 하나를 무작위로 선택
    - return: 선택된 문장을 반환

    실제 제시어와 관계없이 준비된 문장 중 하나를 반환한다.
    AI를 연결하기 전에 게임이 정상적으로 작동하는지 테스트하기 위한 메서드이다.
    """
    def describe(self, prompt):
        sentences = [
            "누구나 한 번쯤 본 적이 있습니다.",
            "떠올리면 기분이 좋아집니다.",
            "설명하기가 생각보다 어렵습니다.",
        ]
        return random.choice(sentences)

    # 라이어로 의심되는 플레이어를 지목하는 메서드입니다.
    # '2번, 이유: ...'와 같은 형식의 문자열을 반환합니다.
    def vote(self, prompt, players):
        numbers = []
        for player in players:
            if player.my_number != self.my_number:
                numbers.append(player.my_number)
        return f"{random.choice(numbers)}번, 이유: 그냥요!"

    # 라이어로 지목된 경우 제시어를 추측하는 메서드입니다.
    # 더미 플레이어는 추측을 할 수 없으므로, 정답(word)을 받아 두고 절반의 확률로 맞힙니다.
    def guess(self, prompt, word):
        return random.choice([word, "모르겠어요."])

# 더미 플레이어를 생성하고, describe(), vote(), guess() 메서드를 테스트합니다.
test_players = [Player("테스트 플레이어1"), Player("테스트 플레이어2"), Player("테스트 플레이어3")]

# 더미 플레이어들에게 테스트용 번호를 부여합니다.
for i in range(len(test_players)):
    test_players[i].my_number = i + 1

# 1번 플레이어의 메서드를 테스트합니다.
for i in range(5):
    print(test_players[0].describe("테스트 프롬프트"))
    print(test_players[0].vote("테스트 프롬프트", test_players))
    print(test_players[0].guess("테스트 프롬프트", "테스트 제시어"))
    print("-----")

# ## 5. 순서와 라이어 정하기

# - 순서를 무작위로 섞은 후 그 순서대로 플레이어 번호(`my_number`)를 부여하고 라이어를 선정하는 함수를 작성합니다.
# - 이 함수는 플레이어 객체들이 담긴 리스트를 입력으로 받아서 각각 1, 2, 3 중 하나의 플레이어 번호를 부여합니다.
# - 이 함수는 플레이어 중 라이어 한 명을 선정합니다.
# - 게임을 여러 판 해도 라이어가 한 명이 되도록, 라이어를 정하기 전에 모든 플레이어의 `is_liar`를 `False`로, `word`를 빈 문자열로 되돌립니다.
# - 이 함수는 입력으로 받은 리스트의 순서와 플레이어 객체의 속성을 직접 바꿉니다. 반환하는 값은 없습니다.

# Q4. get_nums_and_liar(players) 함수를 작성하세요.

# 완성된 get_nums_and_liar() 함수를 테스트합니다.

# 순서와 라이어 여부를 무작위로 부여합니다.
def get_nums_and_liar(players):

    # 플레이어 순서를 무작위로 섞기
    random.shuffle(players)

    # 플레이어 번호 시작
    number = 1

    # 플레이어 번호 부여 및 초기화
    for player in players:
        player.my_number = number
        player.is_liar = False
        player.word = ""
        number += 1

    # 라이어 한 명 선정
    liar = random.choice(players)
    liar.is_liar = True

# 완성된 get_nums_and_liar() 함수를 테스트합니다.

# 순서와 라이어 여부를 무작위로 부여합니다.
get_nums_and_liar(test_players)

# 테스트 플레이어들의 번호와 라이어 여부를 출력합니다.
for player in test_players:
    print(player.name, player.my_number, player.is_liar)

# ## 6. 제시어 나눠 주기

# - 라이어가 아닌 플레이어의 `word` 속성에 제시어를 담습니다. 라이어의 `word`는 빈 문자열로 남겨 둡니다.
# - 함수로 만들지 않고 아래 셀에서 바로 작성해 테스트합니다. 이 코드는 마지막에 게임 시작 함수 안으로 옮깁니다.
# - 테스트에는 앞에서 `choose_topic()`으로 받아 둔 `topic`과 `word`를 사용합니다.

# Q5. 라이어가 아닌 플레이어에게 제시어를 나눠 주는 코드를 작성하세요.
"""
- for player in test_players: 플레이어 리스트에서 한 명씩 가져와 반복
- player.is_liar: 해당 플레이어가 라이어인지 확인하는 속성
- not: True와 False를 반대로 바꾸는 논리 연산자
- if not player.is_liar: 플레이어가 라이어가 아닌 경우에만 실행
- player.word = word: Q2에서 무작위로 선택한 제시어를 플레이어에게 저장

라이어는 제시어를 알면 안 되므로 시민에게만 제시어를 나눠 준다.
라이어의 word는 Q4에서 초기화한 빈 문자열("")로 유지된다.

예시) 제시어가 "김밥"인 경우
- 플레이어1 (False) → "김밥"
- 플레이어2 (True)  → ""
- 플레이어3 (False) → "김밥"
"""
for player in test_players:
    if not player.is_liar:
        player.word = word

# 확인: 라이어만 제시어가 비어 있어야 합니다.
for player in test_players:
    print(player.my_number, player.name, player.is_liar, player.word)

# ## 7. 프롬프트 준비

# - LLM 플레이어에게 보낼 프롬프트를 만드는 함수 세 개입니다. 이 셀은 제공되는 코드이므로 그대로 실행하면 됩니다.
# - `make_describe_prompt(player, topic, history)`: 설명할 차례인 플레이어에게 보낼 프롬프트
# - `make_vote_prompt(player, players, history)`: 지목할 차례인 플레이어에게 보낼 프롬프트
# - `make_guess_prompt(player, topic, history)`: 라이어로 지목된 플레이어에게 보낼 프롬프트
# - `history`는 지금까지 나온 설명을 순서대로 담은 리스트입니다. `"1번 홍길동: 설명 문장"` 형식의 문자열을 담습니다.
# - 규칙 문서(`rules`)와 글자 수 제한(`MAX_LENGTH`)은 앞에서 만든 변수를 그대로 사용합니다.

# 플레이어의 역할을 알려 주는 문장을 만듭니다.
def make_role_text(player):
    if player.is_liar:
        return "당신은 라이어입니다. 제시어를 모릅니다."
    return f"당신은 라이어가 아닙니다. 제시어는 '{player.word}'입니다."


# 설명 기록 리스트를 한 줄에 하나씩 적은 문자열로 만듭니다.
def make_history_text(history):
    if len(history) == 0:
        return "(아직 없음)\n"
    text = ""
    for line in history:
        text += f"- {line}\n"
    return text

def make_describe_prompt(player, topic, history):
    return f"""당신은 라이어 게임에 참가한 플레이어 '{player.name}'입니다.

{rules}

주제: {topic}
{make_role_text(player)}

지금까지 나온 설명:
{make_history_text(history)}
당신이 설명할 차례입니다. {MAX_LENGTH}자 이내의 한 문장으로 설명하세요.
제시어를 그대로 말하지 마세요. 설명 문장만 답하세요."""

def make_vote_prompt(player, players, history):
    player_list = ""
    for other in players:
        player_list += f"{other.my_number}번: {other.name}\n"

    return f"""당신은 라이어 게임에 참가한 플레이어 '{player.name}'입니다.

{rules}

{make_role_text(player)}

플레이어 목록:
{player_list}당신은 {player.my_number}번입니다. 자기 자신은 지목할 수 없습니다.

지금까지 나온 설명:
{make_history_text(history)}
라이어로 의심되는 플레이어 한 명을 지목하세요.
반드시 아래 예시와 같은 형식으로, 번호로 시작해서 한 줄로 답하세요.

답변 예시:
2번, 이유: 설명이 다른 사람들과 어울리지 않았습니다."""


def make_guess_prompt(player, topic, history):
    return f"""당신은 라이어 게임의 라이어 '{player.name}'입니다. 라이어로 지목되었습니다.

주제: {topic}

지금까지 나온 설명:
{make_history_text(history)}
제시어가 무엇인지 맞혀 보세요. 단어 하나만 답하세요."""


# 프롬프트가 어떻게 만들어지는지 확인합니다.
print(make_describe_prompt(test_players[0], topic, []))


# ## 8. 설명 두 라운드 진행

# - 순서대로 플레이어가 제시어에 대해 설명하는 코드를 작성합니다.
# - 함수로 만들지 않고 아래 셀에서 바로 작성해 테스트합니다. 이 코드는 마지막에 게임 시작 함수 안으로 옮깁니다.
# 1. 설명 기록을 담을 빈 리스트 `history`를 만듭니다.
# 2. `ROUNDS`만큼 바퀴를 돌고, 바퀴마다 플레이어 순서대로 반복합니다.
# 3. 플레이어마다 `make_describe_prompt()`로 프롬프트를 만들어 `describe()` 메서드에 넘기고, 반환된 설명을 받습니다.
# 4. 규칙을 확인합니다. 설명이 `MAX_LENGTH`보다 길면 앞에서부터 `MAX_LENGTH`자까지만 남기고, 설명에 제시어가 들어 있으면 그 부분을 `OO`로 바꿉니다.
# 5. `"1번 홍길동: 설명 문장"` 형식의 문자열을 만들어 출력하고 `history`에 추가합니다.

# Q6. 설명 두 라운드를 진행하는 코드를 작성하세요.

# ## 9. 지목 답변에서 번호 꺼내기

# - 플레이어의 지목 답변(`"2번, 이유: ..."`)에서 번호를 꺼내 정수로 반환하는 함수를 작성합니다.
# - 답변의 앞뒤 빈칸을 지운 뒤 첫 글자를 정수로 바꿉니다. 바꿀 수 없으면 `0`을 반환합니다. 플레이어 번호는 1부터 시작하므로 `0`은 무효표라는 뜻으로 사용합니다.
# - 빈 문자열이 들어와도 오류가 발생하지 않아야 합니다.
# - 만든 후에는 여러 가지 답변으로 테스트해 보세요.

# Q7. read_vote(answer) 함수를 작성하세요.

# 완성된 read_vote() 함수를 테스트합니다.
print(read_vote("2번, 이유: 설명이 어색했습니다."))    # 2
print(read_vote(" 3번"))                               # 3
print(read_vote("저는 2번이 의심됩니다."))             # 0
print(read_vote(""))                                   # 0

# ## 10. 지목과 개표

# - 순서대로 플레이어의 지목을 받아 표를 세고, 가장 많은 표를 받은 플레이어를 찾는 코드를 작성합니다.
# - 함수로 만들지 않고 아래 셀에서 바로 작성해 테스트합니다. 이 코드는 마지막에 게임 시작 함수 안으로 옮깁니다.
# 1. 플레이어 번호가 키이고 받은 표의 수가 값인 딕셔너리 `votes`를 만듭니다. 모든 플레이어를 0표로 넣어 둡니다.
# 2. 플레이어마다 `make_vote_prompt()`로 프롬프트를 만들어 `vote()` 메서드에 넘기고, 반환된 답변을 출력합니다.
# 3. `read_vote()`로 번호를 꺼냅니다. 없는 번호이거나 자기 번호이면 `해당 플레이어는 정해진 규칙대로 답하지 않아 무효표가 되었습니다.`를 출력하고, 그렇지 않으면 그 번호의 표를 1 늘립니다.
# 4. 개표 결과를 출력합니다.
# 5. 가장 많은 표를 받은 플레이어를 `suspect`에 담습니다. 표가 같으면 순서가 나중인 플레이어가 지목된 것으로 합니다.

# Q8. 지목을 받아 개표하고, 가장 많은 표를 받은 플레이어를 suspect에 담는 코드를 작성하세요.

# ## 11. 결과 판정

# - 지목된 플레이어가 라이어인지에 따라 승패를 정하는 코드를 작성합니다.
# - 함수로 만들지 않고 아래 셀에서 바로 작성해 테스트합니다. 이 코드는 마지막에 게임 시작 함수 안으로 옮깁니다.
# 1. 플레이어 가운데 라이어를 찾아 `liar`에 담습니다.
# 2. 지목된 플레이어(`suspect`)가 라이어가 아니면 라이어의 승리입니다.
# 3. 지목된 플레이어가 라이어이면 `make_guess_prompt()`로 프롬프트를 만들어 `guess()` 메서드에 넘기고, 반환된 답이 제시어와 같으면 라이어의 승리, 다르면 라이어의 패배입니다.
# 4. 승패를 `winner`에 `"라이어"` 또는 `"시민"`으로 담고, 라이어가 누구였는지와 제시어, 승패를 출력합니다.

# Q9. 결과를 판정해 winner에 담고 출력하는 코드를 작성하세요.

# ## 12. 사람 플레이어 생성

# - `Player` 클래스를 물려받아 사람이 직접 입력하는 `HumanPlayer` 클래스를 작성합니다.
# - `__init__()`은 `Player`의 것을 그대로 사용하므로 작성하지 않습니다. 메서드 세 개만 고쳐 씁니다.
# - 세 메서드의 이름과 입력은 `Player`와 같게 둡니다. 사람은 화면에 출력된 내용을 보고 답하므로 `prompt`는 사용하지 않습니다.
# 1. `describe()`: 자신의 역할을 먼저 출력합니다(라이어이면 라이어라는 것, 아니면 제시어). 설명을 입력받아 반환합니다. 설명이 `MAX_LENGTH`보다 길거나 제시어가 들어 있으면 이유를 알려 주고 다시 입력받습니다.
# 2. `vote()`: 라이어로 의심되는 플레이어의 번호와 이유를 입력받아 `"2번, 이유: ..."` 형식의 문자열로 반환합니다.
# 3. `guess()`: 제시어라고 생각하는 단어를 입력받아 반환합니다. 입력으로 받은 정답(`word`)은 사용하지 않습니다.

# Q10. HumanPlayer 클래스를 작성하세요.

# HumanPlayer의 메서드를 테스트합니다.
me = HumanPlayer("나")
me.my_number = 1
me.word = "김밥"

print(me.describe("테스트 프롬프트"))
print(me.vote("테스트 프롬프트", test_players))
print(me.guess("테스트 프롬프트", "김밥"))

# ## 13. LLM 플레이어 생성

# - 먼저 프롬프트를 LLM에 보내고 답을 문자열로 반환하는 `ask_llm()` 함수를 작성합니다. 넷째 날에 만든 함수와 같습니다.
# - 만든 후에는 간단한 프롬프트로 테스트해 보세요.

# Q11. ask_llm(prompt) 함수를 작성하세요.
def ask_llm(prompt):
    # Windows에서 실행할 Codex 프로그램을 찾습니다.
    codex = shutil.which("codex.cmd") or shutil.which("codex")
    if codex is None:
        raise RuntimeError("Codex CLI가 설치되어 있는지 확인하세요.")

    # 매번 빈 폴더에서 새 대화를 시작해 다른 플레이어의 정보를 분리합니다.
    with tempfile.TemporaryDirectory() as folder:
        result = subprocess.run(
            [codex, "exec", "--ephemeral", "--ignore-user-config",
             "--skip-git-repo-check", "--sandbox", "read-only", "-"],
            cwd=folder,
            input="도구를 사용하지 말고 주어진 내용만 보고 한국어로 답하세요.\n" + prompt,
            capture_output=True,
            encoding="utf-8",
            timeout=120
        )

    # 표준 출력에는 Codex의 최종 답변이 담깁니다.
    answer = result.stdout.strip()
    if result.returncode != 0 or not answer:
        raise RuntimeError("Codex 응답 실패. codex login status와 네트워크를 확인하세요.")
    return answer


# 완성된 ask_llm() 함수를 테스트합니다.
print(ask_llm("안녕하세요? 한 문장으로 인사해 주세요."))

# - `Player` 클래스를 물려받아 LLM이 대신 답하는 `LLMPlayer` 클래스를 작성합니다.
# - `__init__()`은 `Player`의 것을 그대로 사용하므로 작성하지 않습니다. 메서드 세 개만 고쳐 씁니다.
# 1. 세 메서드 모두 입력으로 받은 `prompt`를 `ask_llm()`에 넘기고, 받은 답을 반환합니다.
# 2. LLM 호출이 실패해도 게임이 멈추지 않도록 `try-except`로 처리합니다. 실패하면 오류의 내용을 출력하고, `super()`로 `Player`의 같은 메서드를 호출해 대신 답하게 합니다.
# 3. `guess()`는 호출이 실패했을 때 `"모르겠어요."`를 반환합니다. `Player`의 `guess()`는 정답을 받아 답하는 테스트용이기 때문입니다.

# Q12. LLMPlayer 클래스를 작성하세요.

# LLMPlayer의 메서드를 테스트합니다.
ai = LLMPlayer("AI 테스트")
ai.my_number = 2
ai.word = "김밥"
others = [Player("가"), ai, Player("다")]
others[0].my_number = 1
others[2].my_number = 3
test_history = ["1번 가: 소풍 갈 때 자주 싸 갑니다."]

print(ai.describe(make_describe_prompt(ai, "음식", test_history)))
print(ai.vote(make_vote_prompt(ai, others, test_history), others))
print(ai.guess(make_guess_prompt(ai, "음식", test_history), "김밥"))

# ## 14. 게임 시작 함수

# - 지금까지 만든 함수와 테스트한 코드를 순서대로 모아 게임 한 판을 진행하는 `start_game()` 함수를 작성합니다.
# - 이 함수는 플레이어 객체들이 담긴 리스트를 입력으로 받고, 승패(`"라이어"` 또는 `"시민"`)를 반환합니다.
# - 테스트할 때 사용한 `test_players`는 입력으로 받은 `players`로 바꿉니다.
# 1. `choose_topic()`으로 주제와 제시어를 정합니다.
# 2. `get_nums_and_liar()`로 순서와 라이어를 정하고, 플레이어의 순서를 출력합니다.
# 3. 라이어가 아닌 플레이어에게 제시어를 나눠 줍니다.
# 4. 설명을 `ROUNDS`바퀴 진행합니다.
# 5. 지목을 받아 개표하고, 가장 많은 표를 받은 플레이어를 찾습니다.
# 6. 결과를 판정해 출력하고 승패를 반환합니다.

# Q13. start_game(players) 함수를 작성하세요.

# - 먼저 더미 플레이어 세 명으로 게임이 끝까지 진행되는지 확인합니다.

result = start_game([Player("더미 1"), Player("더미 2"), Player("더미 3")])
print(result)

# - 사람 플레이어 한 명과 LLM 플레이어 두 명으로 게임을 시작합니다.

result = start_game([HumanPlayer("나"), LLMPlayer("AI 1"), LLMPlayer("AI 2")])

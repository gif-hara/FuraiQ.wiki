Welcome to the FuraiQ wiki!

## タイトル
- Please Click

## 注釈
- このゲームは「風来のシレン6」のシステムに関する問題集となります。

## クイズ選択画面
- 簡単2択問題編
- お店識別編
- 難易度高めの問題編

## クイズ例題
- Q. デブータの石を敵に当てた場合のダメージは20である
    - A. はい
- Q. デッ界ホールが消える条件はモンスターを30体倒すことである
    - A. いいえ（全ての部屋を探すこと）
- Q. 買値70ギタンの草があります。当てはまる草を全て当てなさい。
    1. 命の草
    1. 混乱草
    1. 弟切草
- Q. タイガーウッホの攻撃力は次のうちどれか選択しなさい。
    1. XX
    1. YY
    1. ZZ
    1. WW
- Q. 使い捨て刀を装備している時に桃まんを食べて攻撃した場合、修正値は下がらない
    - はい

## 設計
- IQuiz
    - public string Message; // 問題文
    - public List<QuizOption> Options; // 選択肢
    - public bool IsCollect(IEnumerable<int> selectedOptionIndexies); // 全ての選択肢を正解したか
- QuizOption
    - public bool IsCorrect;
    - public string Name;
- IQuizBuilder
    - public IQuiz Build(); // クイズを作り出す
- QuizBuilder : ScriptableObject, IQuizBuillder
- BinaryQuizBuilder : QuizBuilder
    - [SerializeField] private string message;
    - [SerializeField] private QuizOption leftOption;
    - [SerializeField] private QuizOption rightOption;
- BasicQuizBuilder : QuizBuilder
    - [SerializeField] private string message;
    - [SerializeField] private string correctOptionName;
    - [SerializeField] private List<string> incorrectOptionNames;
    - [SerializeField] int optionNumberMin;
    - [SerializeField] int optionNumberMax;
- MultiCorrectQuizBuilder : QuizBuilder
    - [SerializeField] private string message;
    - [SerializeField] private List<string> correctOptionNames;
    - [SerializeField] private List<string> incorrectOptionNames;
    - [SerializeField] int optionNumberMin;
    - [SerializeField] int optionNumberMax;
- PriceGuessQuizBuilder : QuizBuilder
    - [SerializeField] private string messageFormat;
    - [SerializeField] private ItemMasterData targetItemMasterData;
    - [SerializeField] int optionNumberMin;
    - [SerializeField] int optionNumberMax;


# arxiv_notion_bot_shared
arXiv（`astro-ph`）の毎日の新着論文バッチ（`/new`）を自動取得し、設定した研究キーワードに基づいて最も関連度の高い論文を1本厳選。**Gemini API**で日本語要約を生成したうえで、**Notionデータベース**へ自動蓄積するシステムです。

GitHub Actionsの無料枠とGemini APIの無料枠のみで動作するため、**サーバー代・ランニングコスト0円**で運用できます。

---

## 📁 リポジトリ構成

GitHubで公開する際は、以下のファイル構成にします。

```text
arxiv-notion-bot/
├── .github/
│   └── workflows/
│       └── daily_arxiv.yml   # 毎朝自動実行するためのGitHub Actions設定
├── main.py                   # 論文取得・採点・AI要約・Notion送信スクリプト
└── README.md                 # 本マニュアル
```

---

## 🚀 詳しい実装・導入手順

### Step 1: NotionデータベースとAPIキーの準備

1. **データベースの作成** Notionで新しいページを作成し、**「テーブル（データベース）」** を作成します。以下の3つのプロパティ（列）を**大文字・小文字を正確に一致させて**作成してください。

   | プロパティ名 | 種類（タイプ） | 用途 |
   | :--- | :--- | :--- |
   | `Title` | タイトル（デフォルト） | 論文タイトル |
   | `URL` | URL | arXiv論文ページへのリンク |
   | `Date` | 日付（Date） | 論文の公開日 |

   > **Note:** Abstract（要旨）とAI日本語要約はページ本文に自動で書き込まれるため、表の列には追加しません。

2. **Database IDの取得** 作成したデータベースをブラウザで開き、URLから32桁の英数字をコピーします。

   ```text
   https://www.notion.so/ワークスペース名/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx?v=yyyy...
                                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                        この32文字が DATABASE_ID です
   ```

3. **Notion Integration（Bot）の作成と接続**

   * [Notion My Integrations](https://www.notion.so/my-integrations) にアクセスし、「新しいインテグレーション」を作成します（名前例：`arXiv Bot`）。
   * 発行された **内部インテグレーションシークレット**（`ntn_...` または `secret_...`）をコピーします（これが `NOTION_TOKEN` です）。
   * **【重要】** 先ほど作ったNotionのデータベース画面に戻り、右上の **`...` メニュー ＞「接続先（Connections）」** から、作成したインテグレーションを追加してアクセスを許可します。

---

### Step 2: Gemini APIキーの取得（無料枠）

1. [Google AI Studio](https://aistudio.google.com/app/apikey) にGoogleアカウントでログインします。
2. **「APIキーを作成（Create API key）」** をクリックし、発行されたキーをコピーします（これが `GEMINI_API_KEY` です）。

   > **Note:** 請求先アカウント（クレジットカード等）を紐づけない限り、無料枠の上限を超えても自動課金されることはありません。

---

### Step 3: GitHubリポジトリの準備とSecretsの登録

1. GitHubでこのリポジトリを **Fork（フォーク）** するか、新規リポジトリを作成します。

2. リポジトリの **Settings** ＞ **Secrets and variables** ＞ **Actions** を開きます。

3. **「New repository secret」** から、以下の3つのシークレットを登録します。

   | Name（大文字・正確に入力） | Secret（値） |
   | :--- | :--- |
   | `NOTION_TOKEN` | Step 1で取得したNotionのシークレットトークン |
   | `DATABASE_ID` | Step 1で取得した32文字のデータベースID |
   | `GEMINI_API_KEY` | Step 2で取得したGemini APIキー |

---

### Step 4: ソースコードの配置

新規リポジトリから構築する場合は、以下の2つのファイルを作成してコミットします（Forkした場合はすでに配置されています）。

#### 1. `main.py`

```python
import requests
import os
import xml.etree.ElementTree as ET
import time
import re
from datetime import datetime
from email.utils import parsedate_to_datetime
from google import genai

# 環境変数からキーを取得
NOTION_TOKEN = os.environ.get("NOTION_TOKEN")
DATABASE_ID = os.environ.get("DATABASE_ID")
GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY")

def clean_html(raw_html):
    """RSSの概要（description）に含まれる不要なHTMLタグを除去"""
    cleanr = re.compile('<.*?>')
    return re.sub(cleanr, '', raw_html)

def parse_pub_date(pub_date_str):
    """RSSのpubDateをNotion用の YYYY-MM-DD 形式に変換"""
    if not pub_date_str:
        return datetime.now().strftime("%Y-%m-%d")
    try:
        dt = parsedate_to_datetime(pub_date_str)
        return dt.strftime("%Y-%m-%d")
    except Exception:
        return datetime.now().strftime("%Y-%m-%d")

def summarize_in_japanese(title, abstract):
    """Gemini APIを使って論文のタイトルとAbstractを日本語で要約"""
    if not GEMINI_API_KEY:
        return "（GEMINI_API_KEYが未設定のため要約をスキップしました）"

    try:
        client = genai.Client(api_key=GEMINI_API_KEY)
        prompt = f"""以下の宇宙物理学の論文について、研究者が内容を素早く把握できるように日本語で要約してください。

【出力形式】
・研究の目的と背景（1〜2文）
・主な手法や観測対象（1〜2文）
・主要な結果と結論（1〜2文）

専門用語（FRB、パルサー、分散量、回転量、干渉計など）は正確に訳すか英語のまま併記してください。

Title: {title}
Abstract: {abstract}
"""
        response = client.models.generate_content(
            model="gemini-3.5-flash-lite",
            contents=prompt,
        )
        return response.text.strip()
    except Exception as e:
        print(f"Gemini APIエラー: {e}")
        return "（AI要約の生成中にエラーが発生しました）"

def fetch_best_paper_from_new():
    """arXivの新着RSSフィードから最高スコアの論文を1本選出"""
    url = 'https://rss.arxiv.org/rss/astro-ph'
    headers = {'User-Agent': 'arxiv-notion-bot/1.0'}

    max_retries = 3
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        if response.status_code == 200:
            break
        elif response.status_code in [503, 429]:
            print(f"arXivサーバー混雑（{response.status_code}）。5秒後に再試行...（{attempt + 1}/{max_retries}回目）")
            time.sleep(5)
        else:
            print(f"arXiv通信エラー: {response.status_code}")
            return None
    else:
        return None

    root = ET.fromstring(response.content)
    items = [elem for elem in root.iter() if elem.tag.endswith('item')]

    if not items:
        print("本日の新着論文が見つかりませんでした。")
        return None

    # スコアリング用のキーワードと重み（すべて小文字で記述）
    keywords_weights = {
        "frb": 10,
        "fast radio burst": 10,
        "interferometer": 8,
        "interferometry": 8,
        "rotation measure": 7,
        "dispersion measure": 7,
        "phased array": 6,
        "lpt": 6,
        "long period transient": 6,
        "long-period transient": 6,
        "burstt": 6,
        "solar radio": 5,
        "pulsar": 5,
        "luminosity function": 4,
        "neutron star": 3,
        "white dwarf": 3
    }

    best_paper = None
    max_score = 0

    for item in items:
        title_elem = desc_elem = link_elem = pub_date_elem = None
        for child in item:
            if child.tag.endswith('title'): title_elem = child
            elif child.tag.endswith('description'): desc_elem = child
            elif child.tag.endswith('link'): link_elem = child
            elif child.tag.endswith('pubDate'): pub_date_elem = child

        if title_elem is None or desc_elem is None:
            continue

        title = title_elem.text or ""
        summary = clean_html(desc_elem.text or "")
        link = link_elem.text or ""
        pub_date = parse_pub_date(pub_date_elem.text if pub_date_elem is not None else None)

        score = 0
        title_lower = title.lower()
        summary_lower = summary.lower()

        for kw, weight in keywords_weights.items():
            kw_lower = kw.lower()
            if kw_lower in title_lower:
                score += weight * 3  # タイトル一致は3倍
            if kw_lower in summary_lower:
                score += weight

        if score > max_score:
            max_score = score
            best_paper = {
                'title': title.replace('\n', ' ').strip(),
                'summary': summary.replace('\n', ' ').strip(),
                'link': link.strip(),
                'pub_date': pub_date,
                'score': score
            }

    if best_paper is None:
        print("本日の新着バッチの中に、設定したキーワードに合致する論文はありませんでした。")

    return best_paper

def send_to_notion(title, link, pub_date, jp_summary, abstract):
    """Notionデータベースに新規ページを作成"""
    notion_url = "https://api.notion.com/v1/pages"
    headers = {
        "Authorization": f"Bearer {NOTION_TOKEN}",
        "Content-Type": "application/json",
        "Notion-Version": "2022-06-28"
    }

    data = {
        "parent": {"database_id": DATABASE_ID},
        "properties": {
            "Title": {"title": [{"text": {"content": title}}]},
            "URL": {"url": link},
            "Date": {"date": {"start": pub_date}}
        },
        "children": [
            {
                "object": "block",
                "type": "heading_2",
                "heading_2": {"rich_text": [{"text": {"content": "日本語要約 (AI)"}}]}
            },
            {
                "object": "block",
                "type": "paragraph",
                "paragraph": {"rich_text": [{"text": {"content": jp_summary[:2000]}}]}
            },
            {
                "object": "block",
                "type": "heading_2",
                "heading_2": {"rich_text": [{"text": {"content": "Abstract (原文)"}}]}
            },
            {
                "object": "block",
                "type": "paragraph",
                "paragraph": {"rich_text": [{"text": {"content": abstract[:2000]}}]}
            }
        ]
    }
    response = requests.post(notion_url, headers=headers, json=data)
    if response.status_code == 200:
        print("Notionへの追加が成功しました！")
    else:
        print(f"Notion APIエラー: {response.status_code} - {response.text}")

def main():
    print("arXivから本日の新着論文（/new）を取得・分析中...")
    best_paper = fetch_best_paper_from_new()

    if not best_paper:
        return

    title = best_paper['title']
    summary = best_paper['summary']
    link = best_paper['link']
    pub_date = best_paper['pub_date']
    score = best_paper['score']

    print(f"Selected Paper: {title} ({pub_date}, Score: {score})")
    print("Geminiで日本語要約を生成中...")
    jp_summary = summarize_in_japanese(title, summary)

    send_to_notion(title, link, pub_date, jp_summary, summary)

if __name__ == "__main__":
    main()
```

#### 2. `.github/workflows/daily_arxiv.yml`

```yaml
name: Daily arXiv to Notion

on:
  schedule:
    # 日本時間の毎朝10:00に実行（UTC 1:00）
    - cron: '0 1 * * *'
  workflow_dispatch: # Actionsタブから手動テスト実行するための設定

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install requests google-genai

      - name: Run script
        env:
          NOTION_TOKEN: ${{ secrets.NOTION_TOKEN }}
          DATABASE_ID: ${{ secrets.DATABASE_ID }}
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
        run: python main.py
```

---

### Step 5: 動作テスト

1. GitHubリポジトリの **「Actions」** タブを開きます。
2. 左メニューの **「Daily arXiv to Notion」** を選択し、右上の **「Run workflow」** をクリックして手動実行します。
3. 緑のチェックマーク（✅）が付き、Notionのデータベースに論文・日付・日本語要約・Abstractが追加されていれば構築完了です。

---

## ⚙️ カスタマイズ方法

* **研究テーマの変更:** `main.py` 内の `keywords_weights` の辞書を自分の専門キーワードに書き換えてください（※必ず小文字で記述）。
* **対象分野の変更:** `url = 'https://rss.arxiv.org/rss/astro-ph'` の末尾を `astro-ph.HE`（高エネルギー天体物理）や `gr-qc` などに変更できます。
* **実行時刻の変更:** `daily_arxiv.yml` の `cron` を変更します（例：日本時間11:00なら `'0 2 * * *'`）。

---

## 🔒 GitHubでソースコードを公開（Public）する際の注意点

研究室メンバーがForkして使えるようにリポジトリを **Public（公開）** にする場合は、以下の3点を必ず確認してください。

1. **APIキーをコードに直書きしない** `NOTION_TOKEN`、`DATABASE_ID`、`GEMINI_API_KEY` はすべて GitHub Secrets 経由（`os.environ.get(...)`）で読み込む設計になっているため、そのまま公開しても安全です。過去のコミット履歴にも秘密の文字列が残っていないか確認してください。
2. **Public化の手順** リポジトリの **Settings** ＞ 一番下の **Danger Zone** ＞ **Change repository visibility** から「Public」に変更します。
3. **Forkしたメンバー側の注意点** リポジトリをForkした直後は、GitHubの仕様で **Actionsが無効（Disabled）** になっていることがあります。Forkした人は **Actions** タブを開き、「I understand my workflows, go ahead and enable them」をクリックして有効化してから利用してください。

---

## 🛠 トラブルシューティング

| 現象・エラーログ | 原因 | 解決策 |
| :--- | :--- | :--- |
| `arXiv通信エラー: 403` | 旧URL（`export.arxiv.org`）やブラウザ偽装User-Agentがブロックされた | `https://rss.arxiv.org/rss/astro-ph` と専用User-Agentを使用する |
| `arXiv通信エラー: 429` / `503` | 短時間の連続テスト実行、またはarXivサーバーの混雑 | 15分ほど時間を空けて再実行する（自動リトライ機能あり） |
| `本日の新着論文が見つかりませんでした` | 土日（arXiv更新休み）、または日本時間9:00〜10:00前の更新待ち | 仕様通りの正常動作。平日の10:00以降に実行する |
| `Gemini APIエラー: 404 NOT_FOUND` | 指定しているGeminiモデルの提供終了 | エラー文の案内に従い、`main.py` の `model=` を最新モデル名に更新する |
| `Notion APIエラー: 404` | インテグレーションがデータベースに接続されていない | NotionのDB右上 `...` ＞「接続先」からBotを追加する |
| `Notion APIエラー: 400` | プロパティ名（`Title`, `URL`, `Date`）のスペル違いや型の不一致 | Notion側の列名と型をStep 1の表と完全に一致させる |

# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：講義動画での出力と異なり、STEP4でaws_aws___search_documentationだけでなく、glossary_search_glossaryも使われていた。用語集には質問に対する情報がないので、なぜだろうと疑問に感じた。AIに質問したところ、「のツール説明文（docstring / description）に「答える前に使うこと」と指示されているため、モデル（LLM）が自律的に判断して先に呼んだから」ということだった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：get_lecture_summaryを追加
- 結果："第2回では何を学びますか？ "の質問に対して使用され、要点が返され質問に回答できた。
- 気づき・疑問：1行足すだけで、エージェント側を変更せずに新しいツールが認識され、要点を押さえた回答ができた。

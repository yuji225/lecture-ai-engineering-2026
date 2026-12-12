# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1は合格、STEP2は不合格、STEP3は合格。
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：runsを見ると、instructions_shaのValueが変わり、pass_rate(合格率), citation_rate(出典付与率), expected_lecture_rate(期待講義回率)が0から1になったことがわかった。トレースを見ると、STEP2は「第N回・PDF p.N」の形式で根拠が出力されておらず、agent.pyのINSTRUCTIONSで根拠ごとに出典をつける指示を消したため、citation_rate, expected_lecture_rateが失敗判定され、pass_rateも失敗と判定された。
- 気づき・疑問：最初にSTEP1〜3を実行したところ、すべて不合格となった。トレースを確認したところ、citation_rate, expected_lecture_rateも1となっているが、pass_rateは0だった。searches_per_questionは0となっており、gate.pyを確認したところ、search_materialsツールを呼び出さないとsearches_per_questionは1とならず、この値が0だからpass_rateも0となっていることがわかった。過去の演習でツールを追加しており、INSTRUCTIONSでsearch_materialsでなくそのツールを呼び出していたことが原因だと気付いた。
今回の場合は、いずれも出典を表示するという回答の合格基準はみたしていたが、呼び出すツールが想定と違っていたために不合格の判定となった。品質ゲートを通ったPRのみ人が見るという話が講義であったが、品質ゲートでエラーとなった傾向をチェックし、評価が適切かを定期的に人がチェックすることも重要と気付いた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：ゲートに、出典に書いたページが検索で取得したページに含まれるかを確かめるルールを追加した。
- 結果：追加後、検索したp.52は合格、検索していないp.99は不合格となることを確認した。RunsのMetricsに追加したcited_pages_retrivedも送るようにsummarizeを変更した。
- 気づき・疑問：

# takeaction-fx-data-public

TAKE ACTION FX（https://takeactionfoundation.net/ ）のデータボード用 JSON の配信リポジトリ（GitHub Pages）。
このリポジトリのファイルは、非公開リポジトリの GitHub Actions が自動で更新します。手で編集しないでください。

| ファイル | 内容 | 更新 |
|---|---|---|
| `data.json` | 主要5銘柄のスプレッド（直近1分足の Ask終値−Bid終値）。出典：Exness | 3時間ごと |
| `tick-stats.json` | 前月のティック履歴から集計した実測スプレッド（平均・中央値・最大・時間帯別）。出典：Exness ティック履歴 | 毎月2日 |

数値は参考値です。実際のスプレッドは相場状況により変動します。

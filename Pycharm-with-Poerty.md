## PycharmでPoetryを使いたい人へ捧ぐ…

### STEP1 
- まずは，[README.md](https://github.com/KatLab-MiyazakiUniv/CameraSystem)の通り進めてください．
---
### STEP2
- Pycharmの`Preference`->`Project: CameraSystem` -> `Project Interpreter`を開く．

#### 注意
今回は，プロジェクト名が`CameraSystem`なので，`Project: CameraSystem`となっています．

例えば，プロジェクト名が`AAA`なら，`Project: AAA`というのがあるはずです．

---
### STEP3
- `Project Interpreter`を開いたら右上に歯車のマークがあると思うので，クリックします．
- 歯車をクリックして，`Add`をクリックします．
- 左側の`Virtualenv Environment`をクリックします．（もしくは，すでに開いた状態になっているかも？）
- 右側の`Existing environment`にチェックを入れます．
- `Existing environment`の`...`となっているボタンをクリックします．
- 出てきたウィンドウから自分の設定したいプロジェクトまで飛んでください．（今回なら`CameraSystem`まで飛ぶ）
- STEP1がきちんとできているとプロジェクト内に`.venv`フォルダがあるので，`.venv` -> `bin` -> `python`を選択後，右下の`OK`をクリックします．
- 設定まで少し時間がかかるので待ちます．
- **終わり！！**
---
#### 参考サイト
- [PycharmのProject:Interpreterで、PoetryのPythonを指定する](https://qiita.com/shigeru0215/items/e1c070f497345a478e69)
- [Poetry: Python の依存関係管理とパッケージングを支援するツール](https://org-technology.com/posts/python-poetry.html)
---
##### お願い
誰か画像入れて！！！
# CYBER BREW 7F通路 広告・ポスター配信用フォルダ（GitHub Pages）

このフォルダ内の画像3枚を、フミさんの GitHub アカウント（`fuminaka1014`）に **`cyberbrew-ads`** という名前の公開リポジトリとしてアップロードするだけで、VRChatワールド **『CYBER BREW』** の7F通路デジタルサイネージ（3枠）が自動更新されるようになります！

## 初回セットアップ手順（1回だけ・約1分）

1. GitHub（https://github.com/fuminaka1014）で **「New repository」** をクリック
2. Repository name に **`cyberbrew-ads`** と入力し、**Public（公開）** を選んで **Create repository**
3. **「uploading an existing file」** をクリックし、このフォルダにある **`ad_01.png`、`ad_02.png`、`ad_03.png`** の3枚をドラッグ＆ドロップして **Commit changes**
4. リポジトリ上部の **Settings** → 左メニューの **Pages** を開く
5. **Branch** を **`main`**（フォルダは `/ (root)`）にして **Save** をクリック
6. 1〜2分待つと、以下のURLが有効になり、VRChatワールドが自動で読み込みます！
   - 枠1：`https://fuminaka1014.github.io/cyberbrew-ads/ad_01.png`
   - 枠2：`https://fuminaka1014.github.io/cyberbrew-ads/ad_02.png`
   - 枠3：`https://fuminaka1014.github.io/cyberbrew-ads/ad_03.png`

## 今後の広告の差し替え方法（Unity不要・ワールド再アップロード不要！）

- GitHubの `cyberbrew-ads` リポジトリ上で、差し替えたい枠のファイル（`ad_01.png` / `ad_02.png` / `ad_03.png`）を **同じファイル名** の新しい画像で上書きアップロードするだけ！
- 推奨比率：**縦長 9:16**（例：`1080×1920` 以下、最大 `2048×2048px` まで・PNG形式）

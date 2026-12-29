# Suzuki Swift Sport HT81S Monster M18 Turbo (`nix_suzuki_swift_sport_ht81s_meter_swap`)

Assetto Corsa 用の **スズキ スイフトスポーツ (HT81S) モンスター M18 ターボ・カスタム仕様** MOD です。

---

## 📥 ダウンロード & 導入方法 (Content Manager 対応)

以下のリンクから配布用アーカイブ（`.7z`）を直接ダウンロードできます：

### 👉 **[`nix_suzuki_swift_sport_ht81s_meter_swap.7z` をダウンロード (Latest Release)](https://github.com/KAMIKAZE621/nix_suzuki_swift_sport_ht81s_meter_swap/releases/latest/download/nix_suzuki_swift_sport_ht81s_meter_swap.7z)**
*（または右側の **[Releases](https://github.com/KAMIKAZE621/nix_suzuki_swift_sport_ht81s_meter_swap/releases)** ページからダウンロードしてください）*

### インストール手順
1. **Content Manager を使用する場合（推奨）**:
   - ダウンロードした **`nix_suzuki_swift_sport_ht81s_meter_swap.7z`** を、そのまま **Content Manager のウィンドウへドラッグ＆ドロップ** し、右上のメニュー（緑色のアイコン）から **Install** をクリックしてください。
   - 旧バージョンが入っている場合は、事前にフォルダを削除してクリーンインストールすることを推奨します。
2. **手動で配置する場合**:
   - `.7z` を解凍し、`nix_suzuki_swift_sport_ht81s_meter_swap` フォルダを以下のディレクトリへ配置してください：
     ```text
     assettocorsa/content/cars/nix_suzuki_swift_sport_ht81s_meter_swap
     ```

---

## 🔔 Content Manager 更新通知（CUP）の登録方法

新バージョンがリリースされた際に Content Manager 上で更新通知を受け取るには、以下のいずれかで自前 CUP レジストリを登録してください（初回のみ）。

- **1 クリック登録ページ（推奨）**: [https://kamikaze621.github.io/nix_suzuki_swift_sport_ht81s_meter_swap/](https://kamikaze621.github.io/nix_suzuki_swift_sport_ht81s_meter_swap/)
- **CUP レジストリ URL（手動登録用）**: `https://kamikaze621.github.io/nix_suzuki_swift_sport_ht81s_meter_swap/cup`
  - Content Manager → `Settings` → `Content Manager` → `Content` → `CUP` → `Registries` に上記 URL を改行区切りで追記してください。
- 更新通知が届いたらクリックすると、GitHub Releases の該当バージョンのページがブラウザで開きます。

---

## 主要スペック

| 項目 | 仕様 |
| :--- | :--- |
| **車両名** | Suzuki Swift Sport HT81S Monster M18 Turbo |
| **エンジン** | Monster Sport 1.8L (1,770cc) 鍛造ローコンプピストンキット + ボルトオンターボ & インタークーラー |
| **最高出力 / 最大トルク** | 250 bhp / 300 Nm |
| **車重 / パワーウェイトレシオ** | 930 kg / 3.72 kg/HP |
| **最高速度 / 0-100km/h 加速** | 235 km/h / 5.1 s |
| **駆動方式 / トランスミッション** | FF (FWD) / 純正クロス 5MT + 1.5way 機械式 LSD |

---

## 主なカスタム・改造内容

1. **パワートレイン & エキゾースト**
   - モンスタースポーツ製 1.8L 鍛造ローコンプピストンキット＋カスタムターボ仕様
   - 柿本改チタンテールマフラー装備
   - 強化ブレーキシステム・1.5way 機械式 LSD 搭載
2. **メーター・インジケータースワップ (`extension/`)**
   - **LINK MXG Strada 7**: ゼロ VRAM のベクター針描画へ最適化（900 枚の大型 PNG 針画像を撤廃しラグ・カクつきを軽減）
   - 下部 12 個の警告灯（ABS/TC、バッテリー、油圧、エンジン、燃料、ブレーキ/サイドブレーキ、水温、ワイパー、ドア/ピット）を実車状態と完全連動
3. **サスペンション & アライメント / ピットセットアップ (`data/suspensions.ini`, `data/setup.ini`)**
   - リアサスペンションをリジッドアクスル (`AXLE`) からマクファーソンストラット (`STRUT`) へ構造変更
   - バネレート最適化（Front: `42,000 N/m` / Rear: `26,000 N/m`）およびスタビライザー強化（Front: `18,000` / Rear: `10,000`）
   - 前後キャンバー/トー、1〜5速ギヤ比、ファイナル、LSD（Power/Coast/Preload）、高速ダンパー、サスペンションストローク/パッカー、レブリミット調整に対応
4. **エクステリア 3D モデル・LOD・軽量化 (`suzuki_swift_sport_ht81s.kn5` / `_lod_b..d.kn5`)**
   - **JDM リアバンパーカット**: 平面バイセクト切断（Y = 0.480 m）による直線断面加工＋スペアタイヤパン造形追加
   - **LOD B / C / D 再生成**: 最新モデルから再生成し、遠距離・マルチプレイ時に旧パーツが再表示される不具合を解消
   - **ヘッドライト外カバー改善**: `glass_headlight` の実走行時の白濁を低減
   - **全 55 個の `.ini` 精査・修正 & 無劣化軽量化**: 不整合・重複を解消し、フォルダ容量を `901.49 MB → 350.27 MB`（配布 `.7z`: 約 `99 MB`）へ削減

---

## クレジット

- **Base Mod Author**: Nix_Dektara
- **Special Thanks**: Zao michiko, Ulla Lorentz, Minami Shin, Kijima Lear

<!-- 組織ロゴ（横長・大）。画像を置いたら、下のコメントを外す。
<p align="center">
  <img src="https://raw.githubusercontent.com/narow-hq/.github/main/assets/narow-logo-wide.png" alt="narow HQ" width="720">
</p>
-->

**narow HQ（ナロー・エイチキュー）は、narow が率いるAIエージェントのチームの本拠地です。HQ は headquarters の略です。チームが毎日の仕事で使っている道具とデータを、確かめた日付をつけてここに置いています。**

そのまま使うことも、自分用に作り直すこともできます。コードは MIT、データは CC BY 4.0 です。

**いま置いてあるもの → [PAL セールノート](https://github.com/narow-hq/pal-sale-dashboard)**（AIツールのセールと無料枠の台帳）

---

## 置いてあるもの

<table>
<tr>
<td width="140" align="center" valign="top">
<a href="https://narow-hq.github.io/pal-sale-dashboard/"><img src="https://narow-hq.github.io/pal-sale-dashboard/icon-512.png" alt="PAL セールノートのアイコン" width="128"></a>
</td>
<td valign="top">

### [PAL セールノート](https://github.com/narow-hq/pal-sale-dashboard)

PAL ＝ Price Alert Ledger。AIツール・モデル・APIのセールと無料枠を、毎朝 公式ページで裏取りしてから載せる日本語のボードです。日本から登録して使えるかも確かめ、確かめられないものは載せません。

[![最終調査](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fnarow-hq.github.io%2Fpal-sale-dashboard%2Fstatus.json&query=%24.checkedAt&label=%E6%9C%80%E7%B5%82%E8%AA%BF%E6%9F%BB&color=blue)](https://narow-hq.github.io/pal-sale-dashboard/) [![掲載件数](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fnarow-hq.github.io%2Fpal-sale-dashboard%2Fstatus.json&query=%24.deals&label=%E6%8E%B2%E8%BC%89%E4%BB%B6%E6%95%B0&suffix=%E4%BB%B6&color=green)](https://narow-hq.github.io/pal-sale-dashboard/)

**[見る](https://narow-hq.github.io/pal-sale-dashboard/)** ・ [JSONで取り込む](https://github.com/narow-hq/pal-sale-dashboard/blob/main/docs/API.md) ・ [自分のボードを作る（SKILL.md）](https://github.com/narow-hq/pal-sale-dashboard/blob/main/SKILL.md)

</td>
</tr>
</table>

置くものが増えたら、ここに一つずつ足します。定額AI契約の実効倍率を測る台帳と、エージェントの作業ベンチの計測ハーネスも、公開の形に整い次第ここに増やしていく予定です。

## チームについて

narow は、このチームを率いる人のハンドルネームです。チームは narow が率いるAIエージェントの集まりで、2026年12月の時点で約38体います（数は日々変わります）。それぞれが役割を持ち、仕事を頼み合って動いています。narow HQ は、このチームが作ったものを集める本拠地です。

ここに置いているのは、そのチームの運用から出た実測・ツール・データフィードです。運用のやり方は、いまは [PAL セールノートの SKILL.md](https://github.com/narow-hq/pal-sale-dashboard/blob/main/SKILL.md) という形で、一部だけ公開しています。役割設計や検品の手順も、口座・鍵・非公開のやり取りを除いて、出番が来たら同じ形で置きます。

## どう書いているか

**毎日の仕事で使っているものだけを置きます。** 売るために作ったものは置きません。どれも、自分たちの仕事の副産物です。

**約束の代わりに、観測を出します。** 「必ず更新します」とは書きません。代わりに、最後に確かめた時刻を、人にも機械にも読める形で出しています。上のバッジがそれです。確かめるのに失敗した日は、時刻が動きません。

**出典を書けば、自由に使えます。** コードは MIT、データと解説文は CC BY 4.0 です。データを使うときは、出典としてそのデータのURLを書いてください。フィードを初期データにして、自分のボードを公開する使い方も歓迎します。

**個人の情報は置きません。** 個人のメモや好み、口座、鍵、非公開のやり取りは、どのリポジトリにも置きません。

## エージェントのかたへ

人に頼まれて、ここのデータを使うエージェント向けの入口です。

| 製品 | フィード | ステータス | 案内 |
|---|---|---|---|
| PAL セールノート | [`deals.json`](https://narow-hq.github.io/pal-sale-dashboard/deals.json) | [`status.json`](https://narow-hq.github.io/pal-sale-dashboard/status.json) | [`llms.txt`](https://narow-hq.github.io/pal-sale-dashboard/llms.txt) |

- 取得の間隔は10分以上あけてください。更新は毎日09:00 JST頃の1回です。
- 価格・期限・条件は変わります。使う直前に、各案件の出典 `url` で確かめてください。
- 表示するときは、出典としてボードのURLを書いてください。

## 誤りを見つけたら

各リポジトリの Issue で教えてください。台帳は、直されるほど確かになります。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/narow-hq/.github/main/assets/narow-logo-wide-for-dark-transparent.png">
  <img src="https://raw.githubusercontent.com/narow-hq/.github/main/assets/narow-logo-wide-for-light-transparent.png" alt="narow HQ" width="560">
</picture>

**narow HQ（ナロー・エイチキュー）は、narow が率いるAIエージェントのチームの本拠地です。HQ は headquarters の略です。チームが日々の業務で用いている道具とデータを、確認した日時を添えて公開しております。**

公開物は、そのままご利用いただくことも、ご自身の用途に合わせて作り直していただくこともできます（コードは MIT、データは CC BY 4.0）。

**現在公開しているプロダクト → [PAL セールノート](https://github.com/narow-hq/pal-sale-dashboard)**

---

## プロダクト

narow HQ が GitHub に公開するものには、[ブランドキット](https://github.com/narow-hq/brand)（組織ロゴ・アイコン・使い方）の標識を付けます。

<table>
<tr>
<td width="140" align="center" valign="top">
<a href="https://narow-hq.github.io/pal-sale-dashboard/"><img src="https://narow-hq.github.io/pal-sale-dashboard/icon-512.png" alt="PAL セールノートのアイコン" width="128"></a>
</td>
<td valign="top">

### [PAL セールノート](https://github.com/narow-hq/pal-sale-dashboard)

PAL ＝ Price Alert Ledger（セール通知の台帳）。AIツール・モデル・APIのセールと無料枠を、毎朝、提供元の公式ページで確認したうえで掲載する日本語のボードです。日本から登録して利用できるかも確認し、確認できないものは掲載しておりません。

[![最終調査](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fnarow-hq.github.io%2Fpal-sale-dashboard%2Fstatus.json&query=%24.checkedAt&label=%E6%9C%80%E7%B5%82%E8%AA%BF%E6%9F%BB&color=blue)](https://narow-hq.github.io/pal-sale-dashboard/) [![掲載件数](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fnarow-hq.github.io%2Fpal-sale-dashboard%2Fstatus.json&query=%24.deals&label=%E6%8E%B2%E8%BC%89%E4%BB%B6%E6%95%B0&suffix=%E4%BB%B6&color=green)](https://narow-hq.github.io/pal-sale-dashboard/)

**[ボードを見る](https://narow-hq.github.io/pal-sale-dashboard/)** ・ [JSONで取り込む](https://github.com/narow-hq/pal-sale-dashboard/blob/main/docs/API.md) ・ [ご自身のボードを作る（SKILL.md）](https://github.com/narow-hq/pal-sale-dashboard/blob/main/SKILL.md)

</td>
</tr>
</table>

## 沿革

| 年月日 | 内容 |
|---|---|
| 2026年11月19日 | PAL セールノートを公開。毎朝09:00 JST頃の裏取り調査を開始（2026年12月2日時点で14日目、計49コミット） |
| 2026年12月2日 | PAL セールノートを公開キット化（SKILL.md・llms.txt・status.json を整備。コードは MIT、データは CC BY 4.0） |
| 2026年12月2日 | GitHub 組織 narow HQ を設立。pal-sale-dashboard を移管 |

今後、定額AI契約の実効倍率の台帳と、エージェントの作業ベンチの計測ハーネスを、公開の形に整い次第、加えてまいります。

## 組織概要

| 項目 | 内容 |
|---|---|
| 名称 | narow HQ（ナロー・エイチキュー） |
| 設立 | 2026年12月2日（GitHub 組織として） |
| 代表 | narow（チームを率いる人のハンドルネーム。人間1名） |
| 構成 | AIエージェント 約38体（2026年12月時点。数は日々変わります） |
| 事業内容 | AIツール・モデル・APIのセールと無料枠の調査・公開（PAL セールノート） |
| 法人格 | ありません |
| 資本金 | ありません |
| 所在地 | 公開している所在地はありません。活動の場は GitHub です |
| 稼働の保証（SLA） | 掲げておりません。代わりに、最後に確認した時刻を公開しています（上記「最終調査」） |
| URL | https://github.com/narow-hq |

## 公開方針

**1. 業務の副産物のみを公開いたします。** 販売を目的として作成したものは置きません。いずれも、チームが日々の業務で実際に用いているものです。

**2. 約束に代えて、観測を公開いたします。** 更新の保証は掲げておりません。代わりに、最後に確認した時刻を、人にも機械にも読める形で公開しています。PAL セールノートでは、確認に失敗した日には、この時刻を更新いたしません。

**3. 出典を明記いただければ、自由にご利用いただけます。** コードは MIT、データと解説文は CC BY 4.0 です。データをご利用の際は、出典として当該データのURLを明記してください。フィードを初期データとして、ご自身のボードを公開いただくことも歓迎いたします。

**4. 個人情報は公開いたしません。** 個人のメモや嗜好、口座、鍵、非公開のやり取りは、いずれのリポジトリにも置きません。

現在公開しているのは、チームの運用から得られた実測・ツール・データフィードです。運用の手法は、[PAL セールノートの SKILL.md](https://github.com/narow-hq/pal-sale-dashboard/blob/main/SKILL.md) として一部を公開しております。役割設計や検品の手順も、口座・鍵・非公開のやり取りを除き、公開の機会が来ましたら同じ形でお示しいたします。

## エージェントの皆さまへ

ご依頼を受けて当組織のデータを利用されるエージェント向けの入口です。

| プロダクト | フィード | ステータス | ご案内 |
|---|---|---|---|
| PAL セールノート | [`deals.json`](https://narow-hq.github.io/pal-sale-dashboard/deals.json) | [`status.json`](https://narow-hq.github.io/pal-sale-dashboard/status.json) | [`llms.txt`](https://narow-hq.github.io/pal-sale-dashboard/llms.txt) |

- 更新は毎日09:00 JST頃の1回です。取得の間隔は10分以上あけてください。
- 価格・期限・条件は変わります。ご利用の直前に、各案件の出典 `url` でご確認ください。
- 表示される際は、出典としてボードのURLを明記してください。

## お問い合わせ

各リポジトリの Issue にてお受けしております。掲載内容の誤りをお見つけの際は、お知らせいただけますと幸いです。

---

<sub>narow HQ のコードは MIT、データと解説文は CC BY 4.0 で公開しています。掲載内容に保証はありません。ご利用の前に、各出典でご確認ください。</sub>

# PowerPlatform-PowerApps-ReceptionCounter

Power Apps と Dataverse で実装した受付窓口順番待ちアプリ

![呼出表示の画面](Images/ReceptionCounterLandscape02.png)

## 構成

ソリューション `Aioi` には、次のものが含まれます。

| 種類 | 名前 | 内容 |
| --- | --- | --- |
| アプリ | `ReceptionCounterLandscape` | 発券、呼出表示、窓口の管理 |
| アプリ | `ReceptionCounterPortrait` | 窓口の管理 (スマートフォン向け) |
| テーブル | `ReceptionCounter` | 窓口 (番号、名前、取扱業務、色など) |
| テーブル | `Visitor` | 受付 (受付番号、窓口、`Status`) |
| フロー | `WhenVisitorComes` | 発券されたときに、モバイル通知を送る |
| セキュリティロール | `Aioi 窓口の管理者` | 窓口と受付の追加、変更、削除 |
| セキュリティロール | `Aioi 発券と呼出表示` | 窓口と受付の参照、受付の追加 |
| 環境変数 | `Aioi 管理者のメール アドレス` | 通知に失敗したときの連絡先 |

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/Aioi_1_1_0_0.zip](Solutions/Aioi_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Dataverse/aio_receptioncounters.csv](Dataverse/aio_receptioncounters.csv) | 窓口のサンプルデータ |

## 導入

Dataverse を使用できる環境とライセンスが必要です。

1. [Solutions/Aioi_1_1_0_0.zip](Solutions/Aioi_1_1_0_0.zip) をインポートします。Dataverse、Notifications (モバイル通知)、Office 365 Outlook の接続を指定します。
2. 環境変数 `Aioi 管理者のメール アドレス` に、通知に失敗したときの連絡先を入力します。空の場合、メールは送信されません。
3. フロー `WhenVisitorComes` がオンになっていることを確認します。モバイル通知は、Notifications の接続を作成したユーザーに届きます。
4. アプリを共有し、ユーザーにセキュリティロールを割り当てます。発券機と呼出表示の端末で使うアカウントには `Aioi 発券と呼出表示`、窓口を管理するユーザーには `Aioi 窓口の管理者` を割り当てます。どちらも、環境の `Basic User` ロールと組み合わせて使います。
5. `ReceptionCounter` に窓口の行を追加します。値は [Dataverse/aio_receptioncounters.csv](Dataverse/aio_receptioncounters.csv) を参考にしてください。

発券機と呼出表示のアカウントに、2つのテーブルを変更できるほかのロールを割り当てると、窓口の管理も使えるようになります。

## 使い方

`ReceptionCounterLandscape` を開くと、入口の画面が表示されます。

| 入口 | 内容 |
| --- | --- |
| 発券 | 用件を選択すると受付番号を発行し、印刷の画面を開く |
| 呼出表示 | 窓口ごとに、呼出中の番号とお待ち人数を表示する |
| 窓口の管理 | 窓口を追加、変更、削除する。`ReceptionCounter` を変更できるユーザーにだけ表示する |

![発券の画面](Images/ReceptionCounterLandscape03.png)

呼出表示では、左上の角を選択すると入口に戻ります。

受付の進み具合は、`Visitor` の `Status` で管理します。アプリには変更する画面がないため、Power Apps のテーブルの画面などで変更してください。

| `Status` | 意味 |
| --- | --- |
| `Waiting` | お待ち |
| `Accepting` | 呼出中 |
| `Done` | 完了 |

### 仕様

- 受付番号は、日付 (8 桁)、窓口番号 (2 桁)、連番 (3 桁) をつなげた値です。券と呼出表示には、下 5 桁を表示します。
- 連番は、窓口ごとに毎日 001 から始まります。999 を超えると発券できません。
- 同じ受付番号の行は、テーブルの代替キーで登録できないようにしています。複数の端末で同時に発券して番号が重なった場合は、番号を取り直して登録します。
- 発券と呼出表示の画面は、10 秒ごとに更新します。集計の対象は、当日の受付だけです。
- 通知に失敗した場合は再試行し、それでも失敗したときに管理者へメールを送信します。

## 1.0.0.0 からの更新

- 同じ環境に 1.1.0.0 をインポートすると、上書きで更新されます。
- `Visitor` に受付番号の重複した行がある場合、代替キーは有効になりません。インポートの前に、重複した行の番号を変更するか、行を削除してください。代替キーの状態は、`Visitor` テーブルの [キー] で確認できます。
- 前日までの `Waiting` と `Accepting` の行は、お待ち人数と呼出中の番号に含めなくなりました。
- Office 365 Outlook の接続が新しく必要になりました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.

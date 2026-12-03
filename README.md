# eCall MSD OAD Decoder

Euro NCAP PC 201 v1.0で定義される eCall の Optional Additional Data（OAD）を、ブラウザーでデコードするツールです。相対OID `8.1` の `optionalAdditionalData.data` を入力すると、衝突箇所、横転検知、前後・左右の速度変化（Δv）、検出上限を表示します。

HTMLファイル1つで動作します。インストールやビルドは不要で、入力データは外部に送信されません。

## 使い方

1. [ecall_oad_decoder.html](./ecall_oad_decoder.html) をダウンロードし、ブラウザーで開きます。
2. 解析済みのMSDログで `optionalAdditionalData.oid` が `8.1` であることを確認し、相対OID欄に入力します。
3. `optionalAdditionalData.data` の5バイトを16進数で入力します。空白区切り（`08 32 D2 84 80`）と連続した10桁（`0832D28480`）に対応します。生のMSD全体を持っている場合は、先にMSDを解析して `oid` と `data` を取り出してください。
4. 「デコード」を押します。結果は日本語の表とコード形式で表示されます。「テキストをコピー」でコード形式をコピーでき、「UPERのビット内訳」で各項目の位置とビット列を確認できます。

## 公式例で試す

「公式例を試す」を押すと、Euro NCAP PC 201 v1.0のAnnex A.2.4に掲載されている `08 32 D2 84 80` をデコードします。

```javascript
INCINFO({
  locationOfImpact: "front",
  rolloverDetected: null,
  deltaV: {
    rangeLimit: 125,
    deltaVX: -45,
    deltaVY: 10
  }
})
```

`INCINFO({...})` はツールが生成する表示形式です。この例では前面で衝突が検知され、速度ベクトルが後方・右方に変化しています。公式例では任意項目の `rolloverDetected` が省略されているため、ツールでは未送信を `null` で表示します。PDF本文には「19 bytes」とありますが、直下に掲載されている16進列は5バイトです。

## 対応範囲

- 相対OID `8.1`、UPERで符号化された5バイトの `INCINFO` に対応します。ASN.1の拡張が使われているペイロードはエラーになります。
- Δvはトリガー時点から250 ms後までの速度ベクトルの差です。単位の換算は行わず、デコードした整数を表示します。衝突前の絶対車速や進行方向を求めるには、別のデータが必要です。
- 整数の符号化範囲はAnnex AのASN.1定義に従います。本文のTable 2の値域を超える場合や、Δv成分が申告された検出上限を超える場合は、画面に注意を表示します。

## 参照資料

- Euro NCAPの衝突情報定義。§6.3.2に相対OID、§7に各項目の意味、Annex AにASN.1定義とUPERの例があります。[PC 201 v1.0 — eCall Additional Data Concept Triggering Incident](https://www.euroncap.com/media/85845/pc-201-ecall-euroncap-oad-v10.pdf)
- eCall MSDの形式と追加データの格納方法。[EN 15722:2020 — eCall minimum set of data](https://cdn.standards.iteh.ai/samples/67105/bdba0711fb7b4b98846e63824df0c781/SIST-EN-15722-2020.pdf)
- ASN.1のPER符号化規則。[ITU-T X.691](https://www.itu.int/rec/T-REC-X.691-202102-I/en)

# テキストボックス、ボタン、ラベル

## マークアップ
WebForm1.aspx
![](20200521151713.png)
```xml
<div>
    Button1を押すと、TextBox1の内容が、Label1に表示されます。<br />
    <asp:TextBox ID="TextBox1" runat="server"></asp:TextBox><br />
    <asp:Button ID="Button1" runat="server" Text="Button" /><br />
    <br />
    <br />
    <asp:Label ID="Label1" runat="server" Text="Label"></asp:Label>
</div>
```


ツールボックスからマークアップにドラッグアンドドロップでテキストボックスや、ラベルが配置できる。
![](20200521151722.png)

## デザイナー
WebForm1.aspx
ツールボックスからデザイナーにドラッグアンドドロップでテキストボックスや、ラベルが配置できる。
![](20200521151733.png)

## コード
WebForm1.aspx.vb
デザイナーのButton1をダブルクリックすると、Button1_clickのコードが作成される。
![](20200521151737.png)
```vb
Label1.Text = TextBox1.Text
```
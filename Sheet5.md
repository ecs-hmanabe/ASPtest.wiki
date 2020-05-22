# SQLSERVER
## Class_SQLSERVER.vb を追加
VB.netフォームアプリ作った時のClassファイルと同一のファイルで動作します。<br />
右クリック　>　追加　>　既存の項目
![](20200522091640.png)

VB.netフォームアプリ作ったところのファイルを選択。
![](20200522091742.png)

Class_SQLSERVER.vbを追加できました。
![](20200522091751.png)

エラーが２件でました。　
![](20200522091801.png)

VB.netフォームアプリ作ったときと同じ作業です、
![](20200522091813.png)

## フォームの開発
コードを追加しました。
![](20200522091915.png)
```xml
-----------------------
<br />
SQLSERVER<br />
<br />
StudentID
<asp:TextBox ID="TextBoxStudentID" runat="server"></asp:TextBox>
<asp:Button ID="ButtonSerch" runat="server" Text="検索" /><br />
FirstName<asp:TextBox ID="TextBoxFirstName" runat="server"></asp:TextBox><br />
LastName<asp:TextBox ID="TextBoxLastName" runat="server"></asp:TextBox><br />
Birthday<asp:TextBox ID="TextBoxBirthday" runat="server"></asp:TextBox><br />
Gender<asp:TextBox ID="TextBoxGender" runat="server"></asp:TextBox><br />
```
コードを追加しました。
![](20200522092105.png)
```vb
Protected Sub ButtonSerch_Click(sender As Object, e As EventArgs) Handles ButtonSerch.Click
    If TextBoxStudentID.Text = "" Then
        Exit Sub
    End If

    Dim sqlcon = New Class_SQLSERVER()
    Dim SQL As String = "SELECT * FROM Students WHERE StudentID = '" & TextBoxStudentID.Text & "';"
    sqlcon.ExecuteWithoutTransaction(SQL)
    Dim dt As DataTable = sqlcon.DataTable

    If dt.Rows.Count = 0 Then
        Exit Sub
    End If

    TextBoxFirstName.Text = dt.Rows(0).Item("FirstName").ToString
    TextBoxLastName.Text = dt.Rows(0).Item("LastName").ToString
    TextBoxFirstName.Text = dt.Rows(0).Item("FirstName").ToString
    TextBoxBirthday.Text = dt.Rows(0).Item("Birthday").ToString
    TextBoxGender.Text = dt.Rows(0).Item("Gender").ToString

End Sub
```

## 動作
初期表示
![](20200522092203.png)
StudentID に 1 を入力し検索ボタン押下で、FirstName以下に入力されました。
![](20200522092249.png)
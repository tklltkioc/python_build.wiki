```shell
Public a, b As Integer
Dim MyArray(10) As Integer




Private Sub CommandButton1_Click()
Dim name As Collection
Set name = New Collection
name.Add "赵", "1"
name.Add "钱", "2"
name.Add "孙", "3"
name.Add "李", "4"
name.Add "周", "5"
name.Add "吴", "6"
name.Add "郑", "7"
name.Add "王", "8"
name.Add "沈", "9"
name.Add "黄", "10"
b = 0

Do While True
a = 1 + Int(Rnd() * 10)
Label1.Caption = name(a)

Dim Savetime As Single

Savetime = Timer

While Timer < Savetime + 0.005

DoEvents

Wend


If b = 1 Then

   Exit Do

End If

Loop


End Sub

Private Sub CommandButton2_Click()
Dim name As Collection
Set name = New Collection
name.Add "赵", "1"
name.Add "钱", "2"
name.Add "孙", "3"
name.Add "李", "4"
name.Add "周", "5"
name.Add "吴", "6"
name.Add "郑", "7"
name.Add "王", "8"
name.Add "沈", "9"
name.Add "黄", "10"
b = 1
s = 0
For i = 1 To 10
s = s + MyArray(i - 1)
Next
If s < 110 Then
Do
a = Int((10 - 1 + 1) * Rnd + 1)
Loop While MyArray(a - 1) = 11
MyArray(a - 1) = 11
Label1.Caption = name(a)
Else
Label1.Caption = "都抽完了，你丫想累死我啊！"
End If
End Sub

Private Sub Image1_Click()

End Sub

Private Sub Label1_Click()

End Sub

```
https://zhuanlan.zhihu.com/p/71948425
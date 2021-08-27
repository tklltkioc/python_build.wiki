```shell
Public a, b As Integer
Dim MyArray(10) As Integer

Private Sub CommandButton1_Click()
b = 0

Do While True
a = 1 + Int(Rnd() * 10)
Label1.Caption = a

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
Label1.Caption = a
Else
Label1.Caption = "都抽完了，你丫想累死我啊！"
End If
End Sub

Private Sub Image1_Click()

End Sub

Private Sub Label1_Click()

End Sub

```

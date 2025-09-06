Imports Microsoft.VisualBasic.PowerPacks
Public Class Form1
    Dim a, b(15), c As Integer

    Private Sub Button1_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Button1.Click
        a = 1 : c = 0
    End Sub

    Private Sub Button2_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Button2.Click
        a = 2 : c = 0
    End Sub

    Private Sub Button3_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Button3.Click
        SerialPort1.Close() : End '結束程式
    End Sub

    Private Sub Button4_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Button4.Click
        If SerialPort1.IsOpen Then                  '判斷是否有連藍芽裝置
            SerialPort1.Write("R0")                 '清除板子上紅燈
            SerialPort1.Write("G0")                 '清除板子上綠燈
            Button4.Text = "Connect Bluetooth"      '無連線的話，顯示Connect Bluetooth
            SerialPort1.Close()
        Else
            Button4.Text = "Disconnect Bluetooth"   '有連線的話，顯示Disconnect Bluetooth
            SerialPort1.Open()                      '啟動藍芽
            SerialPort1.Write("R0")                 '清除板子上紅燈
            SerialPort1.Write("G0")                 '清除板子上綠燈
        End If
    End Sub

    Private Sub Form1_Load(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles MyBase.Load
        b(0) = 1
        b(1) = 2
        b(2) = 4
        b(3) = 8
        b(4) = 16
        b(5) = 32
        b(6) = 64
        b(7) = 128
        b(8) = 0
    End Sub

    Private Sub Timer1_Tick(ByVal sender As System.Object, ByVal e As System.EventArgs) Handles Timer1.Tick
        Label1.Text = "Current Time：" + TimeOfDay  '執行螢幕上顯示時分秒

        '執行螢幕上燈號全變成白色
        For i = 0 To 7
            R(i).FillColor = Color.White
            G(i).FillColor = Color.White
        Next i
        If SerialPort1.IsOpen Then '判斷是否有連藍芽裝置
            For i = 0 To 7
                G(i).FillColor = Color.DarkGreen
                R(i).FillColor = Color.DarkRed
            Next i
            SerialPort1.Write("G0")                 '清除板子上綠燈
            SerialPort1.Write("R0")                 '清除板子上紅燈
            '執行綠燈
            If a = 1 Then SerialPort1.Write("G" & b(c)) : d(b(c))
            '執行紅燈
            If a = 2 And c < 9 Then SerialPort1.Write("R" & 2 ^ c) : d(2 ^ c)

        End If
        If c > 15 Then c = 15 Else c = c + 1 '計數值加1
    End Sub

    Private Sub d(ByVal n As Integer)
        For i = 0 To 7
            If a = 1 And n Mod 2 = 1 Then G(i).FillColor = Color.GreenYellow
            If a = 2 And n Mod 2 = 1 Then R(i).FillColor = Color.Red
            n = n \ 2
        Next i
    End Sub

    Function G(ByVal i As Integer) As OvalShape
        G = ShapeContainer1.Shapes(i + 8)
    End Function

    Function R(ByVal i As Integer) As OvalShape
        R = ShapeContainer1.Shapes(i)
    End Function
End Class

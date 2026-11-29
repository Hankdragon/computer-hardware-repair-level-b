# 電腦硬體裝修乙級（Computer Hardware Repair, Level B）

這裡放的是我準備 **電腦硬體裝修乙級** 技術士技能檢定時寫的程式。

目前收錄 **第二站** 的 Visual Basic .NET 程式，原本放在 GitHub Gist，現在整理到這個 repository 方便保存與分享。

- 原始 Gist：[電腦硬體裝修乙級第二站程式](https://gist.github.com/Hankdragon/c2ca0c483e899a77528d2d841671ffa7)

## 檔案結構

```
.
├── README.md          說明文件（就是這份）
└── station-2/
    └── Form1.vb       第二站程式（Windows Forms 主表單）
```

## 第二站程式在做什麼

這是一個 Windows Forms 程式，透過 **藍牙序列埠（SerialPort）** 控制板子上的 8 顆綠燈與 8 顆紅燈，並在螢幕上用 16 個圓形圖案同步顯示燈號狀態。

| 元件 | 功能 |
| --- | --- |
| `Button1` | 切換為「綠燈」模式，計數從 0 重新開始 |
| `Button2` | 切換為「紅燈」模式，計數從 0 重新開始 |
| `Button3` | 關閉序列埠並結束程式 |
| `Button4` | 連線 / 中斷藍牙，按鈕文字會在 `Connect Bluetooth` 與 `Disconnect Bluetooth` 之間切換 |
| `Timer1` | 每次觸發時更新畫面上的時間，並送出下一個燈號 |
| `Label1` | 顯示 `Current Time：` 加上目前時間 |

### 燈號怎麼跑

- **綠燈模式**：依序送出 `G1`、`G2`、`G4` … `G128`，也就是綠燈從第 1 顆一路移到第 8 顆，最後全部熄滅。
- **紅燈模式**：依序送出 `R1`、`R2`、`R4` … `R128`，紅燈同樣由第 1 顆移到第 8 顆。
- 每次送新燈號前，會先送 `G0`、`R0` 把板子上的燈清掉。

### 送給板子的指令格式

指令是「顏色字母 + 數字」，數字代表 8 顆燈的二進位狀態（第 1 顆是 1，第 2 顆是 2，第 3 顆是 4 …）。

| 指令 | 意思 |
| --- | --- |
| `G0` / `R0` | 綠燈 / 紅燈全部熄滅 |
| `G1` | 只亮第 1 顆綠燈 |
| `R128` | 只亮第 8 顆紅燈 |

## 執行環境

- Visual Studio（Visual Basic .NET，Windows Forms 專案）
- Visual Basic Power Packs（`Microsoft.VisualBasic.PowerPacks`）：用來畫圓形燈號 `OvalShape`
- 一個已和電腦配對的藍牙序列埠裝置（在 `SerialPort1` 設定對應的 COM 埠）

### 表單上需要的元件

`Form1.vb` 只有程式碼，表單設計檔（`Form1.Designer.vb`）沒有一起保存，所以在 Visual Studio 裡要自己拉出這些元件：

- `Button1` ～ `Button4`、`Label1`
- `Timer1`（記得設定 `Interval` 並啟用）
- `SerialPort1`
- `ShapeContainer1`，裡面放 16 個 `OvalShape`
  - 第 0 ～ 7 個：紅燈
  - 第 8 ～ 15 個：綠燈

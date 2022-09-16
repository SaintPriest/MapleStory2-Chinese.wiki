# 如何編輯?
## 前置
* 需要前往此專案: https://github.com/Miyuyami/MS2Tools
* 在Release下載該程式
* 需要安裝 .NET 3.1
* 請記住該程式放在哪裡，因為後面需要
* 遊戲的Xml.m2d和Xml.m2h檔案(通常在遊戲Data資料夾裡)
## 匯出Xml
1. 找到MS2Extract右鍵選擇編輯以打開它
2. 第16行請編輯它: .\MS2Extract.exe '(arg1)' '(arg2)' 1 $input $output $syncMode $logMode > $outputLogPath
3. arg1 是Xml.m2d和Xml.m2h資料夾位址，通常在 C:\Nexon\MapleStory2\Data裡，請備分好原始的Xml.m2d和Xml.m2h以防萬一。接著請
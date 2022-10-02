# 如何編輯?
## 前置
* 需要前往此專案: https://github.com/Miyuyami/MS2Tools
* 在Release下載該程式
* 需要安裝 .NET 3.1
* 請記住該程式放在哪裡，因為後面需要
* 遊戲的Xml.m2d和Xml.m2h檔案(通常在遊戲Data資料夾裡)
## 匯出Xml
1. 找到MS2Extract右鍵選擇編輯以打開它
2. 第16行請編輯它: .\MS2Extract.exe "(arg1)" "(arg2)" 1 $input $output $syncMode $logMode > $outputLogPath
3. arg1 是要導出Xml.m2d和Xml.m2h資料夾路徑，通常在 C:\Nexon\MapleStory2\Data裡，請備分好原始的Xml.m2d和Xml.m2h以防萬一。接著請自行創建資料夾放置在好找到檔案的地方(建議都英文)
4. arg2 是匯出Xml後的資料夾路徑，會是一個Xml資料夾，裡面有一大堆Xml檔案，一樣設定資料夾路徑在好找到檔案的地方(可以和arg1一樣)
5. 執行.\MS2Extract.exe "(arg1)" "(arg2)" 1，注意命令列要在MS2Tools的資料夾位址
6. 請複製一份Xml資料夾，找到string\cn，你可以開始進行漢化工作，請確保不要動到縮排否則遊戲讀取該Xml會失敗(看不到字)
## 打包Xml
**警告!修改string資料夾以外的地方將導致封號，本漢化專案一律不負責自行打包Xml所帶來的封號風險**

**之前有玩家修改string資料夾以外的地方來使用遊戲錯誤(已遭到封號1年，詳細: https://reurl.cc/W1mVgy https://reurl.cc/qNR32y)，因此只有在Release裡的Xml保證不會有任何問題，並且嚴禁修改string以外資料夾**
1. 找到MS2Create右鍵選擇編輯以打開它
2. 第16行請編輯它: .\MS2Create.exe "(arg1)" "(arg2)" "Xml" "NS2F" 1
3. arg1: Xml資料夾位址
4. arg2: 打包後的Xml檔案位址
5. 執行.\MS2Create.exe "(arg1)" "(arg2)" "Xml" "NS2F" 1，注意命令列要在MS2Tools的資料夾位址，Xml.m2d檔案通常約68Mb，Xml.m2h檔案約970kb
6. 複製Xml.m2d和Xml.m2h至C:\Nexon\MapleStory2\Data即完成
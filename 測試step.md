## 翻轉交易測試：
***
1. 打開終端機
2. 輸入`git clone https://github.com/wush978/ FlippedTradingClassroom.git`<br>
   把翻轉交易clone下來到你想要放的資料夾裡面
3. 輸入`cd FlippedTradingClassroom`<br>
   把目錄移到FlippedTradingClassroom
4. 輸入`git checkout course`
5. 在你的資料夾中新增一個install package的資料夾，例如：course_lib，此目的為如果放在 FlippedTradingClassroom/ 底下，會讓課程   目錄太肥導致安裝錯誤，因為你安裝的套件會被當成課程
6. 輸入`cd ..`<br>
   回到上一頁<br>
   再輸入`R`<br>
   在終端機將R打開
7. 輸入`.libPaths(new = "~/course_lib")`<br>
   新增一個放置packages的路徑
8. 輸入`devtools::install_github('wush978/swirlify', force = TRUE)`<br>
   再輸入`devtools::install_github('wush978/swirl', force = TRUE)`
9. 輸入`q()`<br>
   然後再輸入`n`<br>
   跳出R並且不儲存workspace
10. 輸入`cd FlippedTradingClassroom`<br>
    把目錄移到FlippedTradingClassroom
11. 輸入`Rscript .test_course.R push`<br>
    測試翻轉交易的code，如果沒有問題，就可以來看第一課翻轉交易囉！
12. 打開R開一個project for FlippedTradingClassroom
13. 打開Files，路徑為剛剛下載下來的FlippedTradingClassroom/01-Buy-TSMC/lesson.yaml
14. 先看看第一課的寫法囉！
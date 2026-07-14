# AR-Image-Tracker
# 🏫 NTUB AR Campus Guide (北商 AR 虛擬校園導覽)

這是我與團隊共同開發的 AR (擴增實境) 校園導覽應用程式。透過手機鏡頭掃描北商校園內的特定景點照片，就能在實境中召喚出對應的導覽資訊與互動介面！

## 🔍 開發幕後與技術設定

雖然這款 App 需要實際安裝在手機上掃描才能看到互動效果，但您可以透過下方的開發畫面了解我的實作邏輯：

<img width="1363" height="696" alt="01" src="https://github.com/user-attachments/assets/804ddc5d-ded9-49ee-a385-831eb292d29e" />
▲ Unity 編輯器實作畫面**：我在專案中建置了 ARCamera，並設定了多組 Image Target (圖像追蹤標靶，包含體育室、InBody 檢測區、學生餐廳等)，確保掃描不同照片時能精準觸發對應的虛擬 UI 與導覽內容。

<img width="1438" height="810" alt="01" src="https://github.com/user-attachments/assets/0accdeb0-2528-4d69-8e5c-7651ceeadb47" />
<img width="1441" height="810" alt="01" src="https://github.com/user-attachments/assets/c95686dc-4035-411b-bbd3-47f554718511" />
<img width="1438" height="810" alt="01" src="https://github.com/user-attachments/assets/c4f5bfde-69f5-47f2-907b-202d8c1d2d67" />
<img width="1440" height="809" alt="01" src="https://github.com/user-attachments/assets/ec9400f4-743d-4c04-9ba3-b99d1077da4b" />
<img width="1440" height="810" alt="01" src="https://github.com/user-attachments/assets/4a389fc7-9383-4143-82f3-b1887f4a0ab0" />
▲ AR 辨識目標圖**：這是設定為觸發條件的校園實體場景照片。

## 🛠️ 開發技術與亮點
* **開發環境**：Unity 
* **核心技術**：AR 圖像追蹤 (Image Tracking)、多標靶同時管理、UI 介面整合 (Canvas/Panel/Button)
* **導覽場景**：涵蓋校史簡介、美髮部、影印部、學生餐廳、體育室及 InBody 檢測區等 5 大主題場景。

Welcome to the oop-proj wiki!

# Introduction
This is a mini-scale project for my Object Oriented Programming course during my freshman year.  
Language: Mostly C/C++ syntax in C#  
(We learn C/C++ in the course but C# Windows Form is used to make the process of creating a complete game easier.)  
Environment: Visual Studio  

# Rough Plan
(Was written in .docx in Chinese, might have some formatting problem.)
OOP Final Project  
2D Third Person Single Player Dungeon Shooter  
作者：0610862 游祖霖，0610782 劉瑞傑  
題目：地下城闖關射擊游戲  
IDE：Visual C#  
目標，大致內容：  
第三人稱視角單人射擊闖關游戲。游戲環境設計采取樓層及房間制，玩家每進入一個新房間就會有怪物（或寶箱）生成，若是怪物玩家必須清完才可離開房間，游戲最終會有boss。

  
系統流程圖架構  
![Architecture](https://i.imgur.com/xtSqDyt.png)

游戲物件：
1.	地圖
* 為靜態地圖，當玩家走出邊界，會轉換成對應的下一個地圖。
2.	玩家
* 人物的移動
* 血量和能量計算及顯示
3.	子彈
* 射出軌跡計算
4.	怪物
* 血量
* 攻擊方式
5.	寶箱
* 隨機生成武器升級或補品  


分工  
游祖霖  
* 地圖，關卡設計，怪物  

劉瑞傑  
* 玩家，子彈，寶箱

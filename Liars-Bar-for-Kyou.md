# 【骗子酒馆】数据包的维基——Liar's Bar for Kyou
## 欢迎来玩MC版的骗子酒馆！
通过安装这个数据包，你可以与小伙伴一起，在minecraft里玩最近非常火的steam游戏《骗子酒馆》，游戏规则和steam版一致，下面来讲解安装方法和游戏规则！
![15](https://github.com/user-attachments/assets/cadccf8a-44f8-4747-b005-ac00fa145fda)<br>

# 安装、配置、规则
这是一个数据包，需要安装在服务端，客户端需要安装对应的资源包。<br>

## 一、安装数据包和资源包<br>

（1）首先要把数据包文件放到游戏存档目录下的datapacks文件夹里。<br>
![1](https://github.com/user-attachments/assets/4da24cc0-0461-4676-a34f-e2231965f1a5)<br>

（2）把资源包文件放到游戏目录下的resourcepacks文件夹里，并在游戏中选用。<br>
![2](https://github.com/user-attachments/assets/b1a11f1a-8e41-4b16-96e1-bf2eb650a7d3)<br>
![3](https://github.com/user-attachments/assets/4b37b756-2dd7-45a8-912a-49bf8d697e70)<br>

## 二、启用数据包<br>

（1）运行命令 `/datapack list` <br>
这将显示你可以使用的数据包，如果显示已启用了该数据包就不用下面的启用步骤了。<br>
![4](https://github.com/user-attachments/assets/062fe388-be8f-4fce-acfc-5fb6ab8f517a)<br>

（2）然后运行 `/datapack enable "file/Liar's_Bar_for_Kyou_1.0.1_for_1.21.zip"`<br>
根据下载的版本也可能是`/datapack enable "file/Liar's_Bar_for_Kyou_x.x.x_for_1.xx.zip"`<br>
（3）显示加载成功则成功加载了数据包。<br>

## 三、游戏配置<br>

这需要使用者有OP权限，目前可支持设置五个桌子同时游戏。<br>
（1）运行命令 `/function liar_bar:0_op`<br>
这将显示配置菜单，你可以按“T”键进入聊天框，在聊天框~~~~中设置每桌游戏的坐标、桌子、开关命令方块。<br>
![5](https://github.com/user-attachments/assets/d39d875e-a64d-4eb4-accd-c5d82b5705fe)<br>

（2）点击第一桌的【设置坐标】，输入你想创建桌子的中心点坐标<br>
例如：`/data modify storage jijifujiji_liat_bar a_table_position set value {x:0,y:0,z:0}`<br>
这就在0 0 0点设置了桌子的位置。<br>
![7](https://github.com/user-attachments/assets/0ca19a9c-c439-4a38-a68d-277eb4895f53)<br>

（3）点击第一桌的【生成结构】，将会在前面设置的坐标生成一套简易的桌椅。<br>
![6](https://github.com/user-attachments/assets/efb6bbee-28ee-4939-8290-aa668f892930)<br>
桌椅可以根据自己的需求修改样式。<br>
![8](https://github.com/user-attachments/assets/ec57985f-1d8e-4f79-af50-d6ac70e58a7a)<br>

（4）点击第一桌的【获取命令方块】，这样就获得用于启动游戏和结束游戏的命令方块。<br>
![9](https://github.com/user-attachments/assets/6898897a-ecd7-4065-a9de-bb8929b3dbd3)<br>
（5）在创造模式下，把命令方块放在桌子附近，并用红石信号激活，可以作为游戏的开关。<br>
当然你也可以做一些装饰，让命令方块隐藏起来。<br>
![10](https://github.com/user-attachments/assets/706b40d7-235b-42f8-9c33-4a2f805a709b)<br>

其他的4桌也是同样的设置。如果你想在游戏时下注一些筹码，可以点击【开启赌博模式】按钮，这会让游戏变得更加有趣。<br>

## 四、启动游戏<br>

为了避免多桌游戏同时运行发生冲突，只有桌子附近的玩家才能参与游戏。<br>
![13](https://github.com/user-attachments/assets/91069887-c8b6-4896-a1c7-a0151d24c2bb)<br>

（1）开始游戏,用按钮或者拉杆等信号激活开始游戏的命令方块。<br>
（2）选择模式，如果没有【开启赌博模式】，会自动选择【赌命模式】。<br>
（3）加入游戏，点击【加入xx模式】，在范围内的2到4人可开始游戏。满4人自动开始游戏，不满4人需等待BOSS条20秒结束后开始游戏。<br>
![12](https://github.com/user-attachments/assets/9852086e-2d6b-454c-b078-a9092defa52b)<br>


接下来开始你的游戏吧！<br>

## 五、游戏规则<br>

该游戏规则与Steam版一致，可以由2到4名玩家参与游戏，玩家需要在聊天框中点击按钮进行操作。<br>
### （1）发牌环节：<br>
每小轮游戏共有20张牌，每个玩家发5张牌，其中包含6张【A】、6张【Q】、6张【K】、2张【坤坤牌】。（坤坤牌对应Steam版中的Joker，也就是赖子牌）<br>
每小轮都会选定【A】、【Q】、【K】中的一种牌为主牌，然后把其中一张主牌变为【恶魔牌】。<br>
每个玩家会发一把拥有6发子弹的手枪，6发子弹中只有一发子弹是实弹。<br>
### （2）出牌环节：<br>
在出牌环节，被轮到的玩家可以选择出1至3张牌，或者质疑上家的出牌。<br>
![14](https://github.com/user-attachments/assets/e2e6bac6-ff49-4ef0-8941-1fa577db17ce)<br>
![16](https://github.com/user-attachments/assets/960e6a86-05a9-4d63-8c02-460b7d62591c)
![17](https://github.com/user-attachments/assets/d1e1d640-8b85-4b61-a09f-e60dabd14b83)

### （3）质疑玩家：<br>
如果被质疑玩家出牌皆为主牌，则质疑玩家需要向自己开一枪，<br>
如果被质疑玩家出牌中有非主牌，则被质疑玩家需要向自己开一枪。<br>
开枪之后，无论是否有玩家死亡，都会重新发牌，直到场所只剩下一个玩家，则该玩家获胜。<br>
### （4）【恶魔牌】：<br>
恶魔牌是一张主牌，恶魔牌只可以单出。<br>
如果被质疑的出牌是恶魔牌，则出牌人之外的其他玩家都要向自己开一枪。<br>
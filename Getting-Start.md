1、创建一个蓝图类或C++类继承自VarDefinition，该类用于定义你需要使用的全局变量的类型。你可以在该类定义你任何想要的变量。
![image](https://github.com/user-attachments/assets/7f0af8a3-0365-497a-ab27-8fe7f2346d8a)

2、打开项目设置，在plugins分类下找到GlobalVariableSysteMin的设置，设置Var Definition Class为步骤1所创建的类的class。
![image](https://github.com/user-attachments/assets/7ff7b5c7-f88c-494c-891b-cdb92e74b97f)

3、可以在蓝图中正常使用节点了。
![image](https://github.com/user-attachments/assets/ecb82dc6-f755-4ae5-bf54-35954a8d4c2c)

**1.** Create a Blueprint or C++ class that inherits from `VarDefinition`. This class is used to define the types of global variables you want to use. You can declare any variables you need within this class. You can create several test variables in advance, as shown in the following figure.

![image](https://github.com/user-attachments/assets/7f0af8a3-0365-497a-ab27-8fe7f2346d8a)

**2.** Open your project settings, navigate to the **Plugins** category, and locate the **GlobalVariableSystemMini** section. Set the **Var Definition Class** to the class you created in step 1.  

![image](https://github.com/user-attachments/assets/7ff7b5c7-f88c-494c-891b-cdb92e74b97f)

**3.** You can now use the relevant nodes in Blueprints as expected.  
If the node expands without any data. The situation may be: 
1. Step 1 did not set the correct custom VarDefinitionClass
2. The `VarDefinition` you created does not define any variables. You need to add new variables to the VarDefinition blueprint you created

![image](https://github.com/user-attachments/assets/ecb82dc6-f755-4ae5-bf54-35954a8d4c2c)

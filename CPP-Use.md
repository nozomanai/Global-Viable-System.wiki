1. Create a C++ class that inherits from VarDefinition. This class is used to define the types of global variables you want to use. You can declare any variables you need within this class. 

```C++
UCLASS(BlueprintType)
class FIRSTROGUELITE_API UMyVarDefinition : public UVarDefinition
{
	GENERATED_BODY()

public:

	//Example Variable
	UPROPERTY(EditAnywhere)
	float Health = 0;

	//Example Variable
	UPROPERTY(BlueprintReadWrite)
	TWeakObjectPtr<ANPCBase> LastHitNPC;
};

```

2、Open your project settings, navigate to the Plugins category, and locate the GlobalVariableSystem section. Set the Var Definition Class to the class you created in step 1. ( You can use blueprint classes to inherit your own defined VarDefinition )

3、sample code
```c++
void AMyActor::BeginPlay()
{
	Super::BeginPlay();
	
        // Set
	SET_VARIABLE(UMyVarDefinition,Health,50);
        // Get 
	UGlobalVariableSystem* System2 = UGlobalVariableSystem::Get();
	const UMyVarDefinition* MyVarDefinition = static_cast<const UMyVarDefinition*>(System2->GetVariable());
	float Health = MyVarDefinition->Health;
	
	UE_LOG(LogTemp, Warning, TEXT("%s(%d): Health = %f"), TEXT(__FUNCTION__), __LINE__, Health );
}


//listen change event
{
	FVarKey VarKey = FVarKey(TEXT("Your Listen Field Name"));
	UGlobalVariableSystem* GlobalVariableSystem = UGlobalVariableSystem::Get();  
	check(GlobalVariableSystem);  
	FVarEventHandle EventHandle = GlobalVariableSystem->BindVariableChangedEvent(FVarChangedDelegate::FDelegate::CreateUObject(this, &UListenVariableChangedEvent::OnVariableChanged), VarKey);
}


void UListenVariableChangedEvent::OnVariableChanged(FVarKey VarKey)
{
	// wirte your code
}

```


Welcome to the UE_MenuSystem wiki!

## Day 1 (2025-07-16)

今天制作的内容时使用onlinesubsystem，我理解的onlinesubsystem是UE提供的一个中间件，用于方便和steam等平台对接的。

值的注意的是IOnlineSessionPtr这个东西实际上是个别名，是TSharedPtr<IOnlineSession, ESPMode::ThreadSafe>的别名，这个在UE5.5的时候是默认的，但UE5.0的时候可能不是注意区分

## Day 2 (2025-07-17)
今天学习的是创建Session

首先在头文件里添加了BullprintCallable函数CreateGameSession，然后让蓝图里面设置敲1键触发

然后定义了一个FOnCreateSessionCompleteDelegate 变量，这个变量是个委托变量，在构造函数的时候就对这个变量初始化，调FOnCreateSessionCompleteDelegate::CreateUObject创建然后赋值。传入回调函数OnCreateSessionComplete

问题1：FOnCreateSessionCompleteDelegate即使变量类型，又可以通过FOnCreateSessionCompleteDelegate::CreateUObject创建这个类型的变量

​​FOnCreateSessionCompleteDelegate 的双重角色​​

✅ ​​类型声明​​：定义委托签名（如 void(FName, bool)）。

✅ ​​工厂方法​​：通过静态方法 CreateUObject 生成委托实例，绑定到特定对象的成员函数。

问题2:CreateUObject接受的回调函数现在是&ThisClass::xxx, 能不能直接&xxx

​​&ThisClass::xxx vs &xxx​​

❌ ​​不可用 &xxx​​：成员函数指针必须通过类限定符（&ThisClass::OnCreateSessionComplete）指定上下文。

✅ ​​原因​​：编译器需明确函数所属的类（否则无法解析 this 指针）。

然后定义CreateGameSession，首先将委托加到OnlineSessionInterface里面
OnlineSessionInterface->AddOnCreateSessionCompleteDelegate_Handle(CreateSessionCompleteDelegate);

问题3：为什么这么绕，不可以直接OnlineSessionInterface->AddCreateSessionCallBack(CallBack)直接就是CallBack函数吗,为什么硬要加一层委托，然后再把回调函数塞到委托里面

为何不直接传递回调函数？​​

UE 委托系统通过多层抽象实现以下功能：

​​解耦​​：会话接口不依赖具体对象的生命周期。

​​多播支持​​：允许多个监听者（如同时处理创建成功/失败日志）。

​​安全销毁​​：委托自动解除绑定，避免悬空指针。
```
// 底层实现示例（简化）
void UOnlineSession::CreateSession(...) {
    // 内部保存委托列表
    TArray<FOnCreateSessionCompleteDelegate> Listeners;
    // 完成后触发所有监听者
    for (auto& Delegate : Listeners) Delegate.Execute(SessionName, bSuccess);
}
```

最后创建这里面先用GetNamedSession判断有没有Session，有就销毁，没有就创建。最后调用CreateSession创建。

这里需要注意的是，用的是Steam，所以需要SessionSettings->bUseLobbiesIfAvailable = true;一定要用Steam的大厅
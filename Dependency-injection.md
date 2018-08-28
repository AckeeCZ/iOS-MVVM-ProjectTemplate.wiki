We were using [Swinject](https://github.com/Swinject/Swinject) in a pretty lot of projects some time ago and after this experience we finally decided to stop using it. It was too complicated for new guys in the team and it was just overkill for our needs.

That's why we created our simple protocol based DI.

All services, managers and factories has defined protocol `Has{ServiceName}` or `Has{FactoryName}` as shown on example below.

```swift
protocol HasExampleAPI {
    var exampleAPI: ExampleAPIServicing { get }
}

protocol HasExampleViewModelFactory {
    var exampleVMFactory: () -> ExampleViewModeling { get }
}
```

When you need to use `ExampleAPIService` as a dependency in your VM

```swift
final class ExampleViewModel: BaseViewModel, ExampleViewModeling, ExampleViewModelingActions {
    typealias Dependencies = HasExampleAPI
    
    let exampleAPI: ExampleAPIServicing

    init(dependencies: Dependencies) {
        exampleAPI = dependencies.exampleAPI
        super.init()
    }
}
```
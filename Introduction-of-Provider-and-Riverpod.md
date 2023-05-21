# Introduction to Provider and Riverpod

In this guide, we'll introduce [Provider](https://pub.dev/packages/provider) and [Riverpod](https://pub.dev/packages/hooks_riverpod), which are both state management solutions for Flutter. We will also discuss how to handle dependency injection of a repository, an API client, and a database.

## 1. Add Dependencies to Your Project

Add the `provider` and `hooks_riverpod` dependencies to your `pubspec.yaml`:

```yaml
dependencies:
  flutter_hooks: ^0.18.0
  hooks_riverpod: ^2.1.1
```

After adding these dependencies, retrieve the packages:

```bash
flutter pub get
```

## 2. Provider and Riverpod

Provider is a Flutter library built with the philosophy of InheritedWidget, which is Flutter's built-in widget for propagating information down the widget tree. It allows efficient state management by only rebuilding widgets that need to be updated when the state changes.

Riverpod is a rewrite of the Provider package, aiming to solve some limitations and providing enhanced capabilities. It's a safer, more testable, and more flexible way to manage state.

## 3. Dependency Injection

### Repository
To provide a repository using Riverpod, you can create a `Provider` and make use of the `ProviderContainer`:

```dart
final repositoryProvider = Provider<Repository>((ref) => Repository());

void main() {
  final container = ProviderContainer();
  final repository = container.read(repositoryProvider);
}
```

### API Client
To provide an API client, you can do the same as for the repository:

```dart
final apiClientProvider = Provider<ApiClient>((ref) => ApiClient());

void main() {
  final container = ProviderContainer();
  final apiClient = container.read(apiClientProvider);
}
```

### Database
To provide a database, follow a similar approach:

```dart
final databaseProvider = Provider<AppDatabase>((ref) => AppDatabase());

void main() {
  final container = ProviderContainer();
  final database = container.read(databaseProvider);
}
```

By using Providers, you can make your repository, API client, and database accessible across your app while keeping your code modular and your dependencies well-organized.

### StatefulHookConsumerWidget and ConsumerState

`StatefulHookConsumerWidget` and `ConsumerState` are components of the Hooks_Riverpod package. This is a state management solution in Flutter that combines the ideas of 'hooks' and 'providers' for more flexible and powerful state management.

**StatefulHookConsumerWidget**

A `StatefulHookConsumerWidget` is a Flutter widget that combines the functionality of a `StatefulWidget` with the ability to consume Riverpod providers. Similar to a `StatefulWidget`, a `StatefulHookConsumerWidget` has mutable state over its lifecycle, meaning it can change over time and can be redrawn on the screen.

It also incorporates the functionality of Riverpod's `ConsumerWidget`, which means it has built-in capability to listen to Riverpod providers using the `ref.watch()` or `ref.read()` methods. This allows your widget to respond to changes in your application state, automatically rebuilding and updating when necessary.

Here is a simple example of how to use a `StatefulHookConsumerWidget`:

```dart
class MyWidget extends StatefulHookConsumerWidget {
  @override
  ConsumerState<ConsumerStatefulWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends ConsumerState<MyWidget> {
  @override
  Widget build(BuildContext context) {
    final exampleProvider = ref.watch(exampleProvider);

    return Text('The value is $exampleProvider');
  }
}
```

In this example, `_MyWidgetState` is watching the `exampleProvider`. Any time the `exampleProvider` changes, `MyWidget` will automatically rebuild with the new value.

**ConsumerState**

`ConsumerState` is the state class that you extend in order to interact with Riverpod providers inside a `StatefulHookConsumerWidget`. This class gives you the `ref` property, which you can use to `read`, `watch`, or `listen` to Riverpod providers.

In the `initState` method, you can access Riverpod providers using `ref.read()` or `ref.watch()`. These methods are used to access and interact with the state held by providers:

```dart
class MyWidget extends StatefulHookConsumerWidget {
  @override
  ConsumerState<ConsumerStatefulWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends ConsumerState<MyWidget> {
  @override
  void initState() {
    super.initState();

    final exampleState = ref.read(exampleProvider);
    // Do something with exampleState
  }

  @override
  Widget build(BuildContext context) {
    final exampleProvider = ref.watch(exampleProvider);

    return Text('The value is $exampleProvider');
  }
}
```

In this example, the `initState` method reads the value of `exampleProvider` as soon as the widget state is initialized. The `build` method watches `exampleProvider`, causing the widget to rebuild any time `exampleProvider` changes.

Overall, `StatefulHookConsumerWidget` and `ConsumerState` are powerful tools for creating widgets that are tightly integrated with your Riverpod state management. They allow you to easily access and respond to changes in your application state.

## References
- [Provider on Pub.dev](https://pub.dev/packages/provider)
- [Riverpod on Pub.dev](https://pub.dev/packages/hooks_riverpod)
- [Riverpod Documentation](https://riverpod.dev/docs/getting_started/)
- [Effective State Management in Flutter Using Provider and Riverpod](https://betterprogramming.pub/effective-state-management-in-flutter-using-provider-and-riverpod-56813966b071)

Remember to review the official documentation for both Provider and Riverpod to better understand their capabilities and how to use them effectively.

# Creating Request and Response Classes with `build_runner` and `json_serializable`

In this guide, we will go over how to use the `build_runner` and `json_serializable` packages to generate code for handling JSON serialization in your Flutter application.

## 1. Dependencies

To get started, you will first need to add the required dependencies in your `pubspec.yaml` file:

```yaml
dependencies:
  json_annotation: ^4.3.0

dev_dependencies:
  build_runner: ^2.3.3
  json_serializable: ^6.6.1
```
You can find the latest version of these libraries on [pub.dev](https://pub.dev).

- [build_runner](https://pub.dev/packages/build_runner)
- [json_serializable](https://pub.dev/packages/json_serializable)
- [json_annotation](https://pub.dev/packages/json_annotation)

After updating your `pubspec.yaml` file, run the following command to get the packages:

```bash
flutter pub get
```

## 2. Creating Model Classes

Create your data classes, which represent the structure of the request or response that you're dealing with. Annotate them with `@JsonSerializable()` and add the `@JsonKey` annotations to fields if necessary.

Here's an example of a simple `User` class:

```dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';

@JsonSerializable()
class User {
  final String name;
  final String email;

  User(this.name, this.email);

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);

  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

In this example, `user.g.dart` will be the generated file, and `_$UserFromJson` and `_$UserToJson` are the methods that will be created in that file.

## 3. Running the Code Generator

Once your data classes are set up, you can generate the serialization code. To do this, you will use the `build_runner` package:

```bash
flutter pub run build_runner build
```

This command triggers the code generation process, and you should see the `*.g.dart` files appear in your project. These files contain the generated serialization and deserialization logic for your data classes.

## 4. Using the Generated Code

You can now use the generated code to convert between your data class and a JSON object:

```dart
// Convert JSON object into User instance
Map<String, dynamic> json = {"name": "John Doe", "email": "john.doe@example.com"};
User user = User.fromJson(json);

// Convert User instance into JSON object
Map<String, dynamic> json = user.toJson();
```

## References
- [build_runner on Pub.dev](https://pub.dev/packages/build_runner)
- [json_serializable on Pub.dev](https://pub.dev/packages/json_serializable)
- [json_annotation on Pub.dev](https://pub.dev/packages/json_annotation)

For more detailed information, please refer to the official documentation of [json_serializable](https://pub.dev/packages/json_serializable).

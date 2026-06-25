# Freezed Snippets for Zed
Snippets for the [Freezed](https://pub.dev/packages/freezed) package — the code generator for immutable data classes and JSON serialization in Dart/Flutter.

## Snippets
### Classes
| Prefix | Description |
|--------|-------------|
| `frz`  | Freezed sealed class (copyWith / == / toString) |
| `frj`  | Freezed sealed class with `fromJson` / `toJson` |

### Fields
| Prefix  | Description |
|---------|-------------|
| `freq`  | `required` field |
| `fopt`  | Optional (nullable) field |
| `fdef`  | Field with `@Default` |
| `jkey`  | Field with `@JsonKey(name: ...)` |

## Usage
### `frz` — Freezed sealed class
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';

@freezed
sealed class User with _$User {
  const factory User({
    required String id,
  }) = _User;
}
```

### `frj` — Freezed sealed class with JSON
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';
part 'user.g.dart';

@freezed
sealed class User with _$User {
  const factory User({
    required String id,
  }) = _User;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
```

### `freq` — Required field
```dart
required String name,
```

### `fopt` — Optional field
```dart
String? nickname,
```

### `fdef` — Field with default value
```dart
@Default(0) int age,
```

### `jkey` — Field with @JsonKey
```dart
@JsonKey(name: 'display_name') required String displayName,
```

## Requirements
- [freezed](https://pub.dev/packages/freezed)
- [freezed_annotation](https://pub.dev/packages/freezed_annotation)
- [json_serializable](https://pub.dev/packages/json_serializable) (for `frj` only)

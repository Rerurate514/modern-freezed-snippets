# Freezed Snippets for Zed
Dart/Flutter の不変データクラスと JSON シリアライズを生成する [Freezed](https://pub.dev/packages/freezed) パッケージ向けスニペットです。

## スニペット一覧
### クラス
| プレフィックス | 説明 |
|----------------|------|
| `frz`  | Freezed sealed クラス（copyWith / == / toString） |
| `frj`  | Freezed sealed クラス（fromJson / toJson 付き） |

### インポート
| プレフィックス | 説明 |
|--------|-------------|
| `frzim`| `frz`で追加されるスニペットのimportとpart |
| `frjim`| `frj`で追加されるスニペットのimportとpart |

### フィールド
| プレフィックス | 説明 |
|----------------|------|
| `freq`  | `required` フィールド |
| `fopt`  | オプショナル（nullable）フィールド |
| `fdef`  | `@Default` 付きフィールド |
| `jkey`  | `@JsonKey(name: ...)` 付きフィールド |

## 使い方
### `frz` — Freezed sealed クラス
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

### `frj` — Freezed sealed クラス（JSON 対応）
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

### `frzim` - import and part directive
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';
```

### `frjim` - import and part directives
```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';
part 'user.g.dart';
```

### `freq` — required フィールド
```dart
required String name,
```

### `fopt` — オプショナルフィールド
```dart
String? nickname,
```

### `fdef` — デフォルト値付きフィールド
```dart
@Default(0) int age,
```

### `jkey` — @JsonKey 付きフィールド
```dart
@JsonKey(name: 'display_name') required String displayName,
```

## 必要なパッケージ
- [freezed](https://pub.dev/packages/freezed)
- [freezed_annotation](https://pub.dev/packages/freezed_annotation)
- [json_serializable](https://pub.dev/packages/json_serializable)（`frj` を使う場合のみ）

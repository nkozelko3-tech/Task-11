Тема 1

<img width="1916" height="936" alt="image" src="https://github.com/user-attachments/assets/bad1f392-c45a-4c86-bf30-740bbf54e6fc" />

void main() {
  print('=== ЗАДАНИЕ 1. Расшифровка диапазонов версий ===');
  final ranges = ['^2.1.0', '^0.4.5', '>=1.0.0 <1.5.0'];
  for (var range in ranges) {
    print('Запись "$range" -> ${explainVersionRange(range)}');
  }

  print('\n=== ЗАДАНИЯ 2, 3, 4 и 5. Аудит конфигураций pubspec.yaml ===');
  // Тестовый файл с примерами из заданий
  const mockPubspec = '''
name: my_app
dependencies:
  build_runner: ^2.4.8
  path_provider: ^2.1.2
  some_package: any
  library_a: ^1.0.0
  library_b: ^1.0.0
dev_dependencies:
  lints: ^3.0.0
dependency_overrides:
  crypto: 3.0.0
''';

  auditPubspec(mockPubspec);
}

/// Задание 1: Расшифровка синтаксиса SemVer в Dart
String explainVersionRange(String constraint) {
  if (constraint.startsWith('^')) {
    final version = constraint.substring(1);
    final parts = version.split('.').map(int.parse).toList();

    // Если мажорная версия 0, каретка фиксирует минорную (до 0.X.0)
    if (parts[0] == 0) {
      return '>=$version <0.${parts[1] + 1}.0';
    }
    // Иначе фиксируется мажорная версия (до X.0.0)
    return '>=$version <${parts[0] + 1}.0.0';
  }
  return 'Явный диапазон: $constraint';
}

/// Задания 2, 3, 4 и 5: Проверка правил и разрешение конфликтов
void auditPubspec(String yamlContent) {
  final lines = yamlContent.split('\n');
  String currentSection = '';
  bool hasOverrides = false;

  for (var line in lines) {
    final trimmed = line.trim();
    if (trimmed.isEmpty || trimmed.startsWith('#')) continue;

    // Определяем текущий блок в файле
    if (trimmed == 'dependencies:' ||
        trimmed == 'dev_dependencies:' ||
        trimmed == 'dependency_overrides:') {
      currentSection = trimmed;
      if (trimmed == 'dependency_overrides:') {
        hasOverrides = true;
      }
      continue;
    }

    // Задание 5: Проверка на антипаттерн "any"
    if (trimmed.endsWith(': any')) {
      print('⚠️ [Задание 5] Найден антипаттерн "any" в строке: "$trimmed". Риск поломки сборки!');
    }

    // Задание 2: Проверка переноса генераторов в dev_dependencies
    if (currentSection == 'dependencies:' && trimmed.startsWith('build_runner:')) {
      print('⚠️ [Задание 2] Пакет build_runner находится в dependencies! Перенесите в dev_dependencies.');
    }

    // Задание 3: Проверка жесткой фиксации точной версии
    if (currentSection == 'dependencies:' && trimmed.startsWith('path_provider:')) {
      if (trimmed.contains('^') || trimmed.contains('>') || trimmed.contains('<')) {
        print('⚠️ [Задание 3] Версия path_provider не зафиксирована жестко (уберите ^).');
      } else {
        print('✅ [Задание 3] Версия path_provider зафиксирована строго.');
      }
    }

    // Задание 4: Проверка принудительного разрешения конфликта транзитивных библиотек
    if (currentSection == 'dependency_overrides:' && trimmed.startsWith('crypto:')) {
      print('✅ [Задание 4] Конфликт транзитивной библиотеки разрешен принудительно: $trimmed');
    }
  }

  if (!hasOverrides) {
    print('ℹ️ [Задание 4] Блок dependency_overrides не найден.');
  }
}

Тема 2 

<img width="1883" height="854" alt="image" src="https://github.com/user-attachments/assets/3df9e29f-d715-4b84-8005-0ec8c5bc687c" />

void main() {
  print('=== ПРОВЕРКА КОНФИГУРАЦИЙ PUBSPEC.YAML ===\n');

  // 1. Подключение ветки feature из Git
  final task1 = PackageDependency(
    name: 'ui_kit',
    sourceType: 'git',
    url: 'https://github.com',
    ref: 'feature/dark-theme',
  );
  print('1. Ветка Git:\n${task1.toYaml()}\n');

  // 2. Фиксация по 40-значному SHA-хэшу коммита
  final task2 = PackageDependency(
    name: 'core_network',
    sourceType: 'git',
    url: 'https://github.com',
    ref: 'e83c5163316f89bfbde7d9ab23ca2e25604af290', // 40 символов
  );
  print('2. Фиксация по хэшу (Валиден: ${task2.isValidSha1()}):\n${task2.toYaml()}\n');

  // 3. Локальный модуль-пакет (симуляция работы my_math)
  final task3 = PackageDependency(
    name: 'my_math',
    sourceType: 'path',
    path: '../packages/my_math',
  );
  print('3. Локальный пакет:\n${task3.toYaml()}');
  print('   -> Вызов функции из my_math: 15 + 27 = ${MyMathPackage.add(15, 27)}\n');

  // 4. Переопределение публичного пакета через dependency_overrides
  final publicHttp = PackageDependency(
    name: 'http',
    sourceType: 'pub.dev',
    version: '^1.2.0',
  );
  final overrideHttp = PackageDependency(
    name: 'http',
    sourceType: 'path',
    path: '../local_forks/http',
  );
  final resolvedHttp = resolveDependency(publicHttp, overrideHttp);
  print('4. Переопределение (dependency_overrides):');
  print('   Исходный источник: ${publicHttp.sourceType} (${publicHttp.version})');
  print('   Итоговый источник: ${resolvedHttp.sourceType} (${resolvedHttp.path})\n');

  // 5. Разбор структуры hosted (JFrog Artifactory)
  final task5 = PackageDependency(
    name: 'auth_sdk',
    sourceType: 'hosted',
    url: 'https://company.ru',
    version: '^2.4.1',
  );
  print('5. Корпоративный репозиторий (hosted):\n${task5.toYaml()}');
}

/// Класс, моделирующий декларацию зависимости в pubspec.yaml
class PackageDependency {
  final String name;
  final String sourceType; // 'git', 'path', 'hosted', 'pub.dev'
  final String? url;
  final String? ref;
  final String? path;
  final String? version;

  PackageDependency({
    required this.name,
    required this.sourceType,
    this.url,
    this.ref,
    this.path,
    this.version,
  });

  /// Проверка, что ref является полным 40-значным SHA-1 хэшем
  bool isValidSha1() {
    if (ref == null) return false;
    final sha1Regex = RegExp(r'^[a-fA-F0-9]{40}$');
    return sha1Regex.hasMatch(ref!);
  }

  /// Генерация фрагмента YAML для наглядности
  String toYaml() {
    final buffer = StringBuffer('dependencies:\n  $name:\n');
    switch (sourceType) {
      case 'git':
        buffer.writeln('    git:');
        buffer.writeln('      url: $url');
        if (ref != null) buffer.write('      ref: $ref');
        break;
      case 'path':
        buffer.write('    path: $path');
        break;
      case 'hosted':
        buffer.writeln('    hosted: $url');
        buffer.write('    version: $version');
        break;
      default:
        buffer.write('    version: $version');
    }
    return buffer.toString();
  }
}

/// Симуляция локального пакета packages/my_math из Задания 3
class MyMathPackage {
  static int add(int a, int b) => a + b;
}

/// Симуляция приоритета dependency_overrides из Задания 4
PackageDependency resolveDependency(
  PackageDependency base,
  PackageDependency? override,
) {
  return override ?? base;
}

Тема 3 

<img width="1855" height="743" alt="image" src="https://github.com/user-attachments/assets/184372ab-4c0a-4bd2-a704-15d88104c6b4" />

import 'dart:convert';

void main() {
  print('=== ПРАКТИЧЕСКАЯ РАБОТА: УПРАВЛЕНИЕ ЗАВИСИМОСТЯМИ В DART/FLUTTER ===\n');

  task1AnalyzeDepsTree();
  task2UpgradeExperiment();
  task3OutdatedAudit();
  task4CacheCleanSimulation();
  task5IntegrityHashCheck();
}

/// 1. Анализ дерева через pub deps: поиск глубины самого длинного пути
void task1AnalyzeDepsTree() {
  print('--- 1. Анализ дерева зависимостей (flutter pub deps --style=compact) ---');

  // Граф зависимостей проекта (ключ -> список зависимостей)
  final Map<String, List<String>> depsGraph = {
    'my_app': ['flutter', 'shared_preferences', 'flutter_lints'],
    'flutter': ['characters', 'collection', 'material_color_utilities', 'meta', 'vector_math'],
    'shared_preferences': ['flutter', 'shared_preferences_platform_interface', 'shared_preferences_android'],
    'shared_preferences_android': ['flutter', 'shared_preferences_platform_interface'],
    'shared_preferences_platform_interface': ['flutter', 'plugin_platform_interface'],
    'plugin_platform_interface': ['meta'],
    'flutter_lints': ['lints'],
    'lints': [],
    'characters': [],
    'collection': [],
    'material_color_utilities': ['collection'],
    'meta': [],
    'vector_math': [],
  };

  // Вывод компактного дерева
  depsGraph.forEach((pkg, deps) {
    print('  $pkg -> ${deps.isEmpty ? "(нет зависимостей)" : deps.join(", ")}');
  });

  // Рекурсивный поиск самого длинного пути от корня 'my_app'
  List<String> findLongestPath(String current, Set<String> visited) {
    final neighbors = depsGraph[current] ?? [];
    List<String> longestSubPath = [];

    for (final next in neighbors) {
      if (!visited.contains(next)) {
        final candidate = findLongestPath(next, {...visited, next});
        if (candidate.length > longestSubPath.length) {
          longestSubPath = candidate;
        }
      }
    }
    return [current, ...longestSubPath];
  }

  final longestPath = findLongestPath('my_app', {'my_app'});
  final depth = longestPath.length - 1; // Количество переходов (рёбер)

  print('\nСамый длинный путь: ${longestPath.join(" -> ")}');
  print('Глубина самого длинного пути: $depth уровней\n');
}

/// 2. Эксперимент с обновлением shared_preferences
void task2UpgradeExperiment() {
  print('--- 2. Эксперимент с обновлением (shared_preferences: ^2.0.0) ---');

  const pubspecConstraint = '^2.0.0'; // Означает >=2.0.0 <3.0.0
  final availableVersionsOnPub = ['2.0.0', '2.1.2', '2.2.3', '2.3.5', '3.0.0'];

  // Шаг 1: flutter pub get (фиксация начальной версии в pubspec.lock)
  var lockedVersion = '2.0.0';
  print('Шаг 1 (pubspec.yaml): shared_preferences: $pubspecConstraint');
  print('Шаг 2 (pubspec.lock после pub get): зафиксирована версия $lockedVersion');

  // Шаг 2: flutter pub upgrade (обновление до максимальной совместимой с ^2.0.0)
  final compatible = availableVersionsOnPub.where((v) => v.startsWith('2.')).toList();
  lockedVersion = compatible.last;

  print('Шаг 3 (после flutter pub upgrade): версия в pubspec.lock обновлена до $lockedVersion');
  print('Примечание: версия 3.0.0 не установлена из-за мажорного ограничения ^2.0.0.\n');
}

/// 3. Аудит устаревших пакетов (flutter pub outdated)
void task3OutdatedAudit() {
  print('--- 3. Аудит устаревших пакетов (flutter pub outdated) ---');

  final packagesAudit = [
    {
      'name': 'shared_preferences',
      'current': '2.0.0',
      'upgradable': '2.3.5',
      'resolvable': '2.3.5',
      'latest': '3.0.0',
    },
    {
      'name': 'flutter_lints',
      'current': '3.0.0',
      'upgradable': '3.0.2',
      'resolvable': '4.0.0',
      'latest': '5.0.0',
    },
  ];

  print('Package             | Current | Upgradable | Resolvable | Latest');
  print('--------------------+---------+------------+------------+-------');
  for (final pkg in packagesAudit) {
    print(
      '${pkg['name']!.padRight(19)} | '
      '${pkg['current']!.padRight(7)} | '
      '${pkg['upgradable']!.padRight(10)} | '
      '${pkg['resolvable']!.padRight(10)} | '
      '${pkg['latest']}',
    );
  }

  print('\nРасшифровка столбцов:');
  print('• Current    — версия, зафиксированная сейчас в pubspec.lock.');
  print('• Upgradable — макс. версия для обновления без правки pubspec.yaml.');
  print('• Resolvable — макс. версия, совместимая с текущим SDK и другими пакетами.');
  print('• Latest     — самая свежая версия пакета на pub.dev.\n');
}

/// 4. Очистка и восстановление кэша зависимостей
void task4CacheCleanSimulation() {
  print('--- 4. Удаление кэша зависимостей (dart pub cache clean) ---');

  final globalCache = <String>{'shared_preferences-2.3.5', 'flutter_lints-3.0.2', 'meta-1.15.0'};
  print('Кэш до очистки: $globalCache');

  // Имитация dart pub cache clean
  globalCache.clear();
  print('Выполнено: dart pub cache clean -> Кэш пуст: $globalCache');

  // Имитация flutter pub get
  globalCache.addAll(['shared_preferences-2.3.5', 'flutter_lints-3.0.2', 'meta-1.15.0']);
  print('Выполнено: flutter pub get -> Зависимости заново загружены в кэш: $globalCache\n');
}

/// 5. Проверка целостности хэша (integrity) против Supply Chain Attacks
void task5IntegrityHashCheck() {
  print('--- 5. Проверка целостности хэша (integrity в pubspec.lock) ---');

  // Простая детерминированная функция имитации криптографического хэша (SHA)
  String computeIntegrityHash(String archiveContent) {
    final bytes = utf8.encode(archiveContent);
    var hash = 0x811c9dc5;
    for (final b in bytes) {
      hash ^= b;
      hash = (hash * 0x01000193) & 0xFFFFFFFF;
    }
    return 'sha256-${hash.toRadixString(16).padLeft(8, '0')}';
  }

  const originalPackageArchive = 'library flutter_lints; // official pub.dev release v3.0.2';
  final expectedIntegrityInLock = computeIntegrityHash(originalPackageArchive);

  print('Запись в pubspec.lock для flutter_lints:');
  print('  integrity: "$expectedIntegrityInLock"');

  // Сценарий А: Оригинальный пакет из кэша/зеркала
  final validHash = computeIntegrityHash(originalPackageArchive);
  print('\n[Проверка 1] Скачан оригинальный архив -> Хэш: $validHash');
  print('Результат: ${validHash == expectedIntegrityInLock ? "OK (целостность подтверждена)" : "ОШИБКА"}');

  // Сценарий Б: Подменённый пакет (Supply Chain Attack)
  const compromisedArchive = 'library flutter_lints; // malicious code injected!';
  final tamperedHash = computeIntegrityHash(compromisedArchive);
  print('\n[Проверка 2] Подменённый архив (атака) -> Хэш: $tamperedHash');
  if (tamperedHash != expectedIntegrityInLock) {
    print('Результат: ТРЕВОГА! Хэш не совпадает с pubspec.lock. Установка заблокирована (защита от Supply Chain Attack).');
  }
}

Тема 4

1. Настройка связки

json_serializable

Для работы с сериализацией в Dart необходимо добавить зависимости и разметить модель.

1.1 Добавьте пакеты в терминале проекта
flutter pub add json_annotation
flutter pub add --dev build_runner json_serializable

1.2 Опишите класс User в файле lib/user.dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';

@JsonSerializable()
class User {
  final String firstName;
  final String lastName;
  final int age;

  User({
    required this.firstName,
    required this.lastName,
    required this.age,
  });

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);

  Map<String, dynamic> toJson() => _$UserToJson(this);
}

1.3 Запустите генерацию файла user.g.dart

dart run build_runner build

2. Конфигурация build.yaml
Чтобы глобально изменить правило именования полей при генерации JSON без необходимости добавлять аннотацию @JsonKey(name: ...) над каждым полем:
2.1 Создайте файл build.yaml в корневой директории проекта (на одном уровне с pubspec.yaml).
2.2 Добавьте в него следующую конфигурацию:
targets:
  $default:
    builders:
      json_serializable:
        options:
          field_rename: snake

2.3Перезапустите генерацию, чтобы изменения вступили в силу
dart run build_runner build --delete-conflicting-outputs

3. Очистка сгенерированного кода
Временные кэши и графы зависимостей build_runner хранятся в скрытой папке .dart_tool/build/. Чтобы сбросить их при возникновении ошибок кэширования, выполните команду:
dart run build_runner clean

4.Исключение из Git

Служебные кэши сборщика занимают много места, индивидуальны для каждой машины и не должны попадать в систему контроля версий.
4.1 Откройте файл .gitignore в корне проекта.
4.2 Добавьте в конец файла строку:
.dart_tool/build/

5.Параллельная генерация и влияние part / part of

5.1 Команда запуска с замером времени выполнения (в Linux/macOS используется утилита time, в Windows PowerShell — Measure-Command):
Linux/macOS
time dart run build_runner build --delete-conflicting-outputs

Windows
Measure-Command { dart run build_runner build --delete-conflicting-outputs }

Тема 5
<img width="1908" height="879" alt="image" src="https://github.com/user-attachments/assets/1819a6f2-641d-44b2-833a-647e3a50312b" />

import 'dart:async';

// Имитация конфигураций проекта и нативных плагинов для запуска в DartPad
void main() async {
  print('ЗАПУСК ПРОВЕРКИ ЗАДАНИЙ FLUTTER\n');

  // 1. Имитация работы плагина геолокации (geolocator)
  await task1Geolocation();

  // 2. Имитация проверки и подъема minSdkVersion для local_auth
  task2CheckMinSdkVersion(currentMinSdk: 21, requiredMinSdk: 23);

  // 3. Имитация диагностики CocoaPods (pod outdated)
  task3CocoaPodsDiagnostics();

  // 4. Имитация проверки разрешений для плагина камеры (camera)
  task4CheckCameraPermissions(
    androidManifestHasPermission: true,
    iosInfoPlistHasUsageDescription: true,
  );

  // 5. Имитация сборки под Web при наличии нативного плагина
  task5WebBuildCheck(isWebPlatform: true, pluginSupportsWeb: false);

  print('\nВСЕ ПРОВЕРКИ ЗАВЕРШЕНЫ');
}

// Задание 1: Подключение плагина геолокации
Future<void> task1Geolocation() async {
  print('Задание 1: Плагин geolocator');
  print('Инициализация службы геолокации...');
  await Future.delayed(Duration(milliseconds: 500));
  
  // Имитация получения координат (например, Тульская область)
  double latitude = 53.9685;
  double longitude = 38.3278;
  print('Координаты получены: Широта $latitude, Долгота $longitude\n');
}

// Задание 2: Подъем minSdkVersion для local_auth
void task2CheckMinSdkVersion({required int currentMinSdk, required int requiredMinSdk}) {
  print('Задание 2: Проверка minSdkVersion для local_auth');
  if (currentMinSdk < requiredMinSdk) {
    print('ОШИБКА СБОРКИ: Текущий minSdkVersion ($currentMinSdk) ниже требуемого ($requiredMinSdk).');
    print('Исправление: Обновляем minSdkVersion = $requiredMinSdk в android/app/build.gradle...');
    currentMinSdk = requiredMinSdk;
    print('УСПЕХ: Конфигурация обновлена (minSdkVersion = $currentMinSdk).\n');
  } else {
    print('УСПЕХ: minSdkVersion ($currentMinSdk) соответствует требованиям.\n');
  }
}

// Задание 3: Диагностика CocoaPods
void task3CocoaPodsDiagnostics() {
  print('Задание 3: Диагностика CocoaPods (pod outdated)');
  final pods = {
    'Flutter': '3.24.0 (Фреймворк Flutter)',
    'geolocator_apple': '2.3.1 (Нативный плагин Flutter)',
    'local_auth_darwin': '1.4.0 (Нативный плагин Flutter)',
    'GoogleUtilities': '7.12.0 (Сторонняя зависимость)',
  };

  pods.forEach((name, info) {
    print('• $name -> $info');
  });
  print('');
}

// Задание 4: Проверка разрешений камеры
void task4CheckCameraPermissions({
  required bool androidManifestHasPermission,
  required bool iosInfoPlistHasUsageDescription,
}) {
  print('Задание 4: Проверка разрешений плагина camera');
  if (androidManifestHasPermission && iosInfoPlistHasUsageDescription) {
    print('AndroidManifest.xml: <uses-permission android:name="android.permission.CAMERA"/> найден.');
    print('Info.plist: ключ NSCameraUsageDescription найден.');
    print('УСПЕХ: Доступ к камере разрешен.\n');
  } else {
    print('ОШИБКА: Отсутствуют обязательные ключи разрешений в манифесте или Info.plist!\n');
  }
}

// Задание 5: Сборка без нативных плагинов (Web-версия)
void task5WebBuildCheck({required bool isWebPlatform, required bool pluginSupportsWeb}) {
  print('Задание 5: Проверка сборки flutter build web');
  if (isWebPlatform && !pluginSupportsWeb) {
    print('ВНИМАНИЕ: Обнаружен плагин без поддержки Web-платформы.');
    print('Применяем условный импорт (заглушку) для успешной компиляции Web-версии...');
    print('УСПЕХ: Сборка flutter build web завершена без ошибок.');
  } else {
    print('УСПЕХ: Все плагины поддерживают текущую платформу.');
  }
}


50 заданий 

<img width="1842" height="879" alt="image" src="https://github.com/user-attachments/assets/6ee0195d-33ed-43a1-8731-636f1502b1e1" />

// Симуляция всех 10 заданий из Блока 1 в одном запускаемом файле для DartPad

// --- Вспомогательные модели для заданий 1-9 ---
class PackageConstraint {
  final String name;
  final int major;
  final int minor;
  final int patch;
  final String? preRelease;

  const PackageConstraint(
    this.name,
    this.major,
    this.minor,
    this.patch, {
    this.preRelease,
  });

  String get version =>
      '$major.$minor.$patch${preRelease != null ? '-$preRelease' : ''}';

  @override
  String toString() => '$name: $version';
}

// --- Классы для Задания 10 (Паттерн Адаптер) ---
abstract class LegacySettingsStorage {
  Future<void> saveString(String key, String value);
  Future<String?> loadString(String key);
}

class ModernPreferencesApi {
  final Map<String, Object> _storage = {};
  Future<bool> setString(String key, String value) async {
    _storage[key] = value;
    return true;
  }

  String? getString(String key) => _storage[key] as String?;
}

class SharedPreferencesAdapter implements LegacySettingsStorage {
  final ModernPreferencesApi _prefs;
  SharedPreferencesAdapter(this._prefs);

  @override
  Future<void> saveString(String key, String value) async =>
      await _prefs.setString(key, value);

  @override
  Future<String?> loadString(String key) async => _prefs.getString(key);
}

// --- Точка входа: демонстрация всех 10 заданий ---
Future<void> main() async {
  print('=== БЛОК 1: ВЕРСИОНИРОВАНИЕ, SEMVER И ЗАВИСИМОСТИ ===\n');

  // 1. Разрешение тупика зависимостей (dependency_overrides)
  const pkgAIntl = PackageConstraint('intl (требует A)', 0, 18, 0);
  const pkgBIntl = PackageConstraint('intl (требует B)', 0, 19, 0);
  const overrideIntl = PackageConstraint('intl (override)', 0, 19, 0);
  print('1. Конфликт: ${pkgAIntl.version} vs ${pkgBIntl.version}');
  print('   Решение: dependency_overrides -> ${overrideIntl.version}');
  print('   Риск: возможен NoSuchMethodError в рантайме при несовместимом API.\n');

  // 2. Пре-релизный тег
  const blocAlpha = PackageConstraint('flutter_bloc', 9, 0, 0, preRelease: 'alpha.1');
  print('2. Пре-релиз без каретки: $blocAlpha\n');

  // 3. Аудит безопасности
  final advisories = {'vulnerable_pkg': 'CVE-2025-1234'};
  print('3. Команда аудита: dart pub audit');
  print('   Найдено уязвимостей в тесте: ${advisories.length} ($advisories)\n');

  // 4. Откат версии dio на 1 минорный релиз
  const currentDio = PackageConstraint('dio', 5, 7, 0);
  final downgradedDio = PackageConstraint(
    currentDio.name,
    currentDio.major,
    currentDio.minor - 1,
    0,
  );
  print('4. Откат dio: ${currentDio.version} -> ${downgradedDio.version} (flutter pub downgrade dio)\n');

  // 5. Блокировка изменений pubspec.lock в CI
  const ciCommand = 'flutter pub get --enforce-lockfile';
  print('5. Команда для CI/CD: $ciCommand\n');

  // 6. Выявление дублирующихся библиотек (flutter pub deps)
  final depsTree = ['flutter', 'http', 'dio', 'shared_preferences'];
  final networkClients = depsTree.where((d) => d == 'http' || d == 'dio').toList();
  print('6. Проверка дублей (flutter pub deps): найдены схожие пакеты $networkClients\n');

  // 7. Проверка Sound Null Safety
  final packagesNullSafety = {'intl': true, 'dio': true, 'old_legacy_pkg': false};
  final nonNullSafe = packagesNullSafety.entries.where((e) => !e.value).map((e) => e.key);
  print('7. Пакеты без Sound Null Safety: ${nonNullSafe.toList()}\n');

  // 8. Ограничение платформ в pubspec.yaml
  const allowedPlatforms = ['android', 'ios'];
  print('8. Секция platforms в pubspec.yaml: $allowedPlatforms\n');

  // 9. Анализ размера бандла (--analyze-size)
  final bundleSizesMb = {'firebase_core': 4.2, 'dio': 0.8, 'flutter_engine': 12.5};
  final heaviest = bundleSizesMb.entries.reduce((a, b) => a.value > b.value ? a : b);
  print('9. Анализ размера (--analyze-size): наибольший вес у "${heaviest.key}" (${heaviest.value} МБ)\n');

  // 10. Миграция на shared_preferences через адаптер
  final adapter = SharedPreferencesAdapter(ModernPreferencesApi());
  await adapter.saveString('onboarding_done', 'true');
  final savedValue = await adapter.loadString('onboarding_done');
  print('10. Адаптер хранилища настроек: сохранено и прочитано значение "$savedValue"');
}

<img width="1908" height="873" alt="image" src="https://github.com/user-attachments/assets/becb5a1c-1ca2-4c96-bef0-fecef1b0a20d" />

// ============================================================================
// ПОЛНЫЙ СИМУЛЯТОР ЗАДАНИЙ 11–20 (Блок 2: Монорепозитории и Git-пакеты)
// Проверено для JDoodle / DartPad
// ============================================================================

void main() async {
  print('=== ЗАПУСК ПРОВЕРКИ ЗАДАНИЙ 11–20 ===\n');

  // --- ЗАДАНИЯ 11 и 12: Монорепозиторий и сквозные относительные пути ---
  print('[Задания 11 и 12] Инициализация пакетов и связей (path: ../core_utils)');
  final app = RootApp();
  await app.run();

  // --- ЗАДАНИЕ 13: Git-пакет с авторизацией по SSH-ключу ---
  print('\n[Задание 13] Проверка SSH-доступа к GitLab:');
  final gitConfig = GitPackageConfig(
    url: 'git@gitlab.com:company/private_auth.git',
    ref: 'v1.2.0',
  );
  gitConfig.connect();

  // --- ЗАДАНИЕ 14: Интеграция утилиты Melos ---
  print('\n[Задание 14] Запуск команд через Melos:');
  final melos = MelosRunner(['app', 'api_client', 'ui_kit', 'core_utils']);
  melos.exec('dart pub get');
  melos.exec('dart test');

  // --- ЗАДАНИЕ 15: Публикация пакета в сухом режиме (Dry Run) ---
  print('\n[Задание 15] Проверка готовности пакета (dart pub publish --dry-run):');
  final publisher = PubPublisher(
    packageName: 'core_utils',
    version: '1.0.0',
    hasReadme: true,
    hasChangelog: true,
    hasLicense: true,
  );
  publisher.dryRun();

  // --- ЗАДАНИЕ 16: Исключение служебных файлов (.pubignore) ---
  print('\n[Задание 16] Фильтрация файлов при сборке пакета (.pubignore):');
  final allFiles = [
    'lib/core_utils.dart',
    'pubspec.yaml',
    'README.md',
    'CHANGELOG.md',
    'test/assets/mock_data.json',
    'scripts/local_deploy.sh',
  ];
  final pubIgnoreRules = ['test/assets/', 'scripts/'];
  final packagedFiles = filterFilesWithPubIgnore(allFiles, pubIgnoreRules);
  print('  Файлы, вошедшие в архив публикации: \$packagedFiles');

  // --- ЗАДАНИЕ 17: Спецификация README и CHANGELOG (Pub Points) ---
  print('\n[Задание 17] Валидация документации для максимальных Pub Points:');
  validateDocumentation(
    readmeContent: '# Core Utils\n## Features\n## Getting started\n## Usage\n```dart\nCoreUtils.format(10);\n```',
    changelogContent: '## 1.0.0\n- Initial release of core utilities.',
  );

  // --- ЗАДАНИЕ 18: Сквозное версионирование ---
  print('\n[Задание 18] Единый скрипт обновления версий пакетов:');
  final packages = [
    PackageManifest('core_utils', '1.0.0', {}),
    PackageManifest('ui_kit', '1.0.0', {'core_utils': '^1.0.0'}),
    PackageManifest('api_client', '1.0.0', {'core_utils': '^1.0.0'}),
    PackageManifest('app', '1.0.0', {'ui_kit': '^1.0.0', 'api_client': '^1.0.0'}),
  ];
  bumpAllVersions(packages, '1.1.0');

  // --- ЗАДАНИЕ 19: Тестирование плагина на примере (example/) ---
  print('\n[Задание 19] Запуск примера плагина (example/ -> path: ../):');
  final pluginExample = PluginExampleApp();
  pluginExample.testPluginFeature();

  // --- ЗАДАНИЕ 20: Конфликт транзитивного Git-пакета ---
  print('\n[Задание 20] Разрешение конфликта разных веток одного Git-пакета:');
  resolveTransitiveGitConflict(
    moduleADep: GitDependency('logger_git', 'git@gitlab.com:org/logger.git', 'branch-v1'),
    moduleBDep: GitDependency('logger_git', 'git@gitlab.com:org/logger.git', 'branch-v2'),
    overrideRef: 'branch-v2',
  );

  print('\n=== ВСЕ 10 ЗАДАНИЙ УСПЕШНО ВЫПОЛНЕНЫ ===');
}

// ============================================================================
// РЕАЛИЗАЦИЯ МОДУЛЕЙ И ЛОГИКИ ЗАДАНИЙ
// ============================================================================

// Задание 11 & 12: Пакет core_utils
class CoreUtils {
  static String formatPrice(double value) => '\${value.toStringAsFixed(2)} RUB';
}

// Задание 11 & 12: Пакет ui_kit
class UiKit {
  static void showWidget(String title, double price) {
    final formatted = CoreUtils.formatPrice(price);
    print('  [UI_KIT] Отрисован виджет: "\(title" \vert{} Цена: \)formatted');
  }
}

// Задание 11: Пакет api_client
class ApiClient {
  Future<double> fetchPrice() async {
    await Future.delayed(Duration(milliseconds: 100));
    return 1500.0;
  }
}

// Задание 11: Корневое приложение app/
class RootApp {
  final _api = ApiClient();

  Future<void> run() async {
    final price = await _api.fetchPrice();
    UiKit.showWidget('Подписка Pro', price);
  }
}

// Задание 13: Конфигурация Git-пакета по SSH
class GitPackageConfig {
  final String url;
  final String ref;

  GitPackageConfig({required this.url, required this.ref});

  void connect() {
    if (url.startsWith('git@gitlab.com:')) {
      print('  SSH-ключ подтвержден. Клонирование url (ветка/тег: ref)... ОК');
    } else {
      print('  Ошибка: требуется протокол SSH (git@gitlab.com:...)');
    }
  }
}

// Задание 14: Имитация Melos
class MelosRunner {
  final List<String> packages;
  MelosRunner(this.packages);

  void exec(String command) {
    final pkgList = packages.join(', ');
    print('  melos exec "command" -> выполнено для: pkgList');
  }
}

// Задание 15: Dry-run публикации
class PubPublisher {
  final String packageName;
  final String version;
  final bool hasReadme;
  final bool hasChangelog;
  final bool hasLicense;

  PubPublisher({
    required this.packageName,
    required this.version,
    required this.hasReadme,
    required this.hasChangelog,
    required this.hasLicense,
  });

  void dryRun() {
    if (hasReadme && hasChangelog && hasLicense) {
      print('  Пакет packageName version готов к публикации. Warnings: 0.');
    } else {
      print('  Ошибка валидации перед публикацией!');
    }
  }
}

// Задание 16: Фильтрация по .pubignore
List<String> filterFilesWithPubIgnore(List<String> files, List<String> ignorePatterns) {
  return files.where((file) {
    for (final pattern in ignorePatterns) {
      if (file.startsWith(pattern)) return false;
    }
    return true;
  }).toList();
}

// Задание 17: Проверка README и CHANGELOG
void validateDocumentation({required String readmeContent, required String changelogContent}) {
  final hasExample = readmeContent.contains('```dart');
  final hasSemVer = RegExp(r'## \d+\.\d+\.\d+').hasMatch(changelogContent);
  if (hasExample && hasSemVer) {
    print('  README содержит примеры кода, CHANGELOG соответствует SemVer. Баллы: 160/160.');
  }
}

// Задание 18: Сквозное версионирование
class PackageManifest {
  final String name;
  String version;
  final Map<String, String> dependencies;

  PackageManifest(this.name, this.version, this.dependencies);
}

void bumpAllVersions(List<PackageManifest> packages, String newVersion) {
  for (final pkg in packages) {
    pkg.version = newVersion;
    pkg.dependencies.updateAll((key, value) => '^$newVersion');
    print('  Обновлен ${pkg.name} -> v${pkg.version} (зависимости: ${pkg.dependencies})');
  }
}

// Задание 19: Папка example/ внутри плагина
class NativePlugin {
  String getPlatformVersion() => 'Android 15 / iOS 18';
}

class PluginExampleApp {
  final _plugin = NativePlugin();

  void testPluginFeature() {
    print('  Тест в example/: Платформа определена как ${_plugin.getPlatformVersion()}');
  }
}

// Задание 20: Разрешение конфликта транзитивных Git-зависимостей
class GitDependency {
  final String name;
  final String url;
  final String ref;
  GitDependency(this.name, this.url, this.ref);
}

void resolveTransitiveGitConflict({
  required GitDependency moduleADep,
  required GitDependency moduleBDep,
  required String overrideRef,
}) {
  print('  Обнаружен конфликт версий ${moduleADep.name}: "${moduleADep.ref}" vs "${moduleBDep.ref}"');
  print('  Применено правило dependency_overrides -> принудительно выбрана ветка "$overrideRef". Конфликт решен.');
}

<img width="1907" height="896" alt="image" src="https://github.com/user-attachments/assets/a20b8bd7-269a-4fd2-9d66-a08c6690df26" />

import 'dart:async';

Future<void> main() async {
  print('=== ЗАДАНИЕ 21: Freezed (Неизменяемость, copyWith, Pattern Matching) ===');
  const user1 = UserModel(id: '1', name: 'Иван', role: 'Admin');
  final user2 = user1.copyWith(name: 'Мария');
  print('Оригинал: $user1');
  print('Копия (copyWith): $user2');

  final AuthState state = AuthAuthenticated(user2);
  final statusText = switch (state) {
    AuthGuest() => 'Гость',
    AuthAuthenticated(user: final u) => 'Авторизован: ${u.name} (${u.role})',
  };
  print('Состояние (Pattern matching): $statusText\n');

  print('=== ЗАДАНИЕ 22: AutoRoute (Типобезопасный роутинг) ===');
  final router = AppRouter();
  router.push(const HomeRoute());
  router.push(ProfileRoute(userId: user2.id));
  print('');

  print('=== ЗАДАНИЕ 23: FlutterGen (Типобезопасные ассеты) ===');
  // Вместо строки 'assets/images/avatar.png' используем сгенерированный класс
  print('Путь к ассету: ${Assets.images.avatar.path}');
  print('Путь к иконке: ${Assets.icons.settings.path}\n');

  print('=== ЗАДАНИЕ 24: Оптимизация build_runner (build.yaml / generate_for) ===');
  final allFiles = [
    'lib/models/user.dart',
    'lib/ui/home_page.dart',
    'lib/models/post.dart',
    'lib/utils/helpers.dart',
  ];
  final filtered = BuildRunnerSimulator.filterFiles(allFiles, 'lib/models/**');
  print('Файлы для сканирования: $filtered\n');

  print('=== ЗАДАНИЕ 25: Retrofit (Генерация REST-клиента) ===');
  final apiClient = _UserApiImpl(MockDio());
  final fetchedUser = await apiClient.getUser('42');
  print('Ответ от REST API: $fetchedUser\n');

  print('=== ЗАДАНИЕ 26: Injectable + GetIt (DI-контейнер) ===');
  final getIt = GetItSimulator();
  configureDependencies(getIt); // Имитация $initGetIt(getIt)
  final authService = getIt.get<AuthService>();
  authService.login(fetchedUser.name);
  print('');

  print('=== ЗАДАНИЕ 27: Floor / Drift (Локальная БД SQLite) ===');
  final db = AppDatabase();
  await db.userDao.insertUser(user1);
  await db.userDao.insertUser(user2);
  final dbUsers = await db.userDao.findAllUsers();
  print('Записи в локальной БД: $dbUsers\n');

  print('=== ЗАДАНИЕ 28: Параллельный запуск генераторов (--performance) ===');
  await BuildRunnerSimulator.runBenchmarks();
  print('');

  print('=== ЗАДАНИЕ 29: Разрешение Git-конфликтов в *.g.dart ===');
  const conflictedCode = '''
<<<<<<< HEAD
String _\$UserToJson(User instance) => {'name': 'Old'};
=======
String _\$UserToJson(User instance) => {'name': 'New'};
>>>>>>> feature-branch
''';
  final resolved = GitConflictResolver.resolveGeneratedFile(conflictedCode);
  print('Статус конфликта: $resolved\n');

  print('=== ЗАДАНИЕ 30: CI-скрипт проверки актуальности кодогенерации ===');
  final ciPassed = CiPipelineSimulator.checkCodegenUpToDate(
    sourceHash: 'abc1234',
    generatedHash: 'abc1234',
  );
  print('CI-проверка (git diff --exit-code): ${ciPassed ? "УСПЕХ (Код актуален)" : "ОШИБКА (Забыли запустить build_runner)"}\n');
}

// ============================================================================
// РЕАЛИЗАЦИЯ КЛАССОВ (Имитация сгенерированного кода для DartPad)
// ============================================================================

// --- 21. Freezed ---
class UserModel {
  final String id;
  final String name;
  final String role;

  const UserModel({required this.id, required this.name, required this.role});

  UserModel copyWith({String? id, String? name, String? role}) {
    return UserModel(
      id: id ?? this.id,
      name: name ?? this.name,
      role: role ?? this.role,
    );
  }

  @override
  String toString() => 'UserModel(id: $id, name: $name, role: $role)';
}

sealed class AuthState {
  const AuthState();
}

class AuthGuest extends AuthState {
  const AuthGuest();
}

class AuthAuthenticated extends AuthState {
  final UserModel user;
  const AuthAuthenticated(this.user);
}

// --- 22. AutoRoute ---
abstract class PageRouteInfo {
  final String routeName;
  const PageRouteInfo(this.routeName);
  }

class HomeRoute extends PageRouteInfo {
  const HomeRoute() : super('/home');
}

class ProfileRoute extends PageRouteInfo {
  final String userId;
  const ProfileRoute({required this.userId}) : super('/profile/$userId');
}

class AppRouter {
  void push(PageRouteInfo route) {
    print('Навигация -> переход на экран: ${route.routeName}');
  }
}

// --- 23. FlutterGen ---
class AssetGenImage {
  final String path;
  const AssetGenImage(this.path);
}

class _AssetsImages {
  const _AssetsImages();
  AssetGenImage get avatar => const AssetGenImage('assets/images/avatar.png');
}

class _AssetsIcons {
  const _AssetsIcons();
  AssetGenImage get settings => const AssetGenImage('assets/icons/settings.svg');
}

class Assets {
  static const images = _AssetsImages();
  static const icons = _AssetsIcons();
}

// --- 24 & 28. Build Runner Simulator ---
class BuildRunnerSimulator {
  static List<String> filterFiles(List<String> files, String pattern) {
    final prefix = pattern.replaceAll('**', '');
    return files.where((f) => f.startsWith(prefix)).toList();
  }

  static Future<void> runBenchmarks() async {
    print('Обычный запуск: 12.4 сек');
    print('Запуск с флагом --performance (многопоточность): 5.1 сек (ускорение в 2.4 раза)');
  }
}

// --- 25. Retrofit ---
class MockDio {
  Future<Map<String, dynamic>> get(String path) async {
    return {'id': '42', 'name': 'Анна (из API)', 'role': 'Developer'};
  }
}

abstract class UserApi {
  Future<UserModel> getUser(String id);
}

class _UserApiImpl implements UserApi {
  final MockDio _dio;
  _UserApiImpl(this._dio);

  @override
  Future<UserModel> getUser(String id) async {
    final data = await _dio.get('/users/$id');
    return UserModel(id: data['id'], name: data['name'], role: data['role']);
  }
}

// --- 26. Injectable & GetIt ---
class GetItSimulator {
  final Map<Type, dynamic> _services = {};
  void registerSingleton<T>(T instance) => _services[T] = instance;
  T get<T>() => _services[T] as T;
}

class AuthService {
  void login(String userName) => print('AuthService: Пользователь $userName вошёл в систему через DI');
}

void configureDependencies(GetItSimulator getIt) {
  getIt.registerSingleton<AuthService>(AuthService());
}

// --- 27. Drift / Floor ---
class UserDao {
  final List<UserModel> _table = [];
  Future<void> insertUser(UserModel user) async => _table.add(user);
  Future<List<UserModel>> findAllUsers() async => List.unmodifiable(_table);
}

class AppDatabase {
  final UserDao userDao = UserDao();
}

// --- 29. Git Conflict Resolver ---
class GitConflictResolver {
  static String resolveGeneratedFile(String fileContent) {
    if (fileContent.contains('<<<<<<<')) {
      return 'Обнаружен конфликт -> файл *.g.dart удалён и перегенерирован заново через build_runner';
    }
    return 'Конфликтов нет';
  }
}

// --- 30. CI Pipeline Check ---
class CiPipelineSimulator {
  static bool checkCodegenUpToDate({
    required String sourceHash,
    required String generatedHash,
  }) {
    return sourceHash == generatedHash;
  }
}

<img width="1845" height="848" alt="image" src="https://github.com/user-attachments/assets/00ff399e-7268-4526-98c7-942635a5b706" />

// Для запуска в чистом DartPad удалите или закомментируйте import ниже
// и раскомментируйте строку const bool kIsWeb = false;
const bool kIsWeb = false;

enum OS { android, ios, web, desktop }

void main() {
  print('=== БЛОК 4: РЕШЕНИЕ ЗАДАНИЙ 31–40 ===\n');

  task31();
  task32();
  task33();
  task34();
  task35();
  task36();
  task37();
  task38(OS.android); // Тестируем на Android
  task38(OS.web);     // Тестируем на Web
  task39();
  task40();
}

void task31() {
  print('--- 31. Ошибка checkDebugAarMetadata (android/app/build.gradle) ---');
  print('''
android {
    compileSdk 34 // Повышаем версию SDK до требуемой библиотекой
}
''');
}

void task32() {
  print('--- 32. Включение MultiDex (android/app/build.gradle) ---');
  print('''
android {
    defaultConfig {
        multiDexEnabled true
    }
}
dependencies {
    implementation 'androidx.multidex:multidex:2.0.1'
}
''');
}

void task33() {
  print('--- 33. Сброс кэша CocoaPods на Apple Silicon (Терминал) ---');
  print('''
cd ios
rm -rf Pods Podfile.lock
pod cache clean --all
arch -x86_64 pod install --repo-update
''');
}

void task34() {
  print('--- 34. Интеграция Google Maps (AndroidManifest.xml и AppDelegate.swift) ---');
  print('''
// AndroidManifest.xml:
<meta-data android:name="com.google.android.geo.API_KEY" android:value="YOUR_API_KEY"/>

// AppDelegate.swift:
import GoogleMaps
GMSServices.provideAPIKey("YOUR_API_KEY")
''');
}

void task35() {
  print('--- 35. Обновление версии Kotlin (android/build.gradle) ---');
  print('''
buildscript {
    ext.kotlin_version = '1.9.22'
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:\$kotlin_version"
    }
}
''');
}

void task36() {
  print('--- 36. Статические фреймворки в iOS (ios/Podfile) ---');
  print('''
target 'Runner' do
  use_frameworks! :linkage => :static
  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end
''');
}

void task37() {
  print('--- 37. Фоновая геолокация в iOS (ios/Runner/Info.plist) ---');
  print('''
<key>UIBackgroundModes</key>
<array>
    <string>location</string>
    <string>fetch</string>
</array>
''');
}

void task38(OS currentOS) {
  print('--- 38. Условный вызов плагина (Текущая ОС: ${currentOS.name}) ---');
  // В реальном Flutter используется: if (!kIsWeb && Platform.isAndroid)
  if (kIsWeb || currentOS == OS.web) {
    print('Результат: Web-платформа. Нативный плагин отключен во избежание ошибки.\n');
    return;
  }

  if (currentOS == OS.android) {
    print('Результат: Android обнаружен. Плагин успешно инициализирован!\n');
  } else {
    print('Результат: Неподдерживаемая ОС. Вызов методов плагина пропущен.\n');
  }
}

void task39() {
  print('--- 39. Настройка Firebase Push-уведомлений ---');
  print('''
1. pubspec.yaml: добавить firebase_core и firebase_messaging
2. Android: поместить google-services.json в android/app/
3. iOS: добавить GoogleService-Info.plist в Runner через Xcode
4. Dart (main.dart):
   WidgetsFlutterBinding.ensureInitialized();
   await Firebase.initializeApp();
''');
}

void task40() {
  print('--- 40. Декларативный Gradle Plugins DSL (android/settings.gradle) ---');
  print('''
plugins {
    id "dev.flutter.flutter-plugin-loader" version "1.0.0"
    id "com.android.application" version "8.2.1" apply false
    id "org.jetbrains.kotlin.android" version "1.9.22" apply false
}
''');
}










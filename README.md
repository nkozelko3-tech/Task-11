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
























# Архитектура: рабочие гипотезы

## Почему порт не сводится к копированию файла

Shield TV 2019 запускает Android TV с NVIDIA driver stack и видеопайплайном; Switch запускает Horizon OS с другой ABI, графическими службами, правами и способом отображения. Даже ARM64-библиотека может использовать Android Binder/JNI/HAL и недоступные GPU драйверные вызовы.

## Кандидатная декомпозиция

```text
Source frame (user-owned fixture initially)
  -> acquire surface and synchronize
  -> colorspace / layout conversion
  -> upscale compute path (UNIDENTIFIED; research target)
  -> colorspace / layout conversion
  -> compose/present
```

Глобальный перехват игры и встроенный NVIDIA compute — **отдельные независимые задачи**. Сначала нужно доказать каждую в лабораторном тесте.

## Decision gates

1. **Implementation found?** Есть доказательства бинарного/алгоритмического пути в Shield.
2. **Compute portable?** Есть выполнимый путь без недоступных Android/NVIDIA API.
3. **Frame access possible?** Есть стабильная точка захвата и безопасная синхронизация буферов.
4. **Performance acceptable?** Выигрыш качества оправдывает время кадра/память.
5. **Redistribution lawful?** Репозиторий не распространяет чужой закрытый код.

Провал любого gate может изменить продукт: от «глобальный апскейлер игр» к «отдельный homebrew-плеер» или «исследование без бинарного релиза».

## Принцип сравнения

Не смешивать исходное разрешение игрового рендера с разрешением готового framebuffer и фактическим HDMI/экранным выводом. AI Upscaling Shield для видео **не гарантирует** сопоставимой производительности на GPU, который одновременно рендерит игру.

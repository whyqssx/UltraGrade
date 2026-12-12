# UltraGrade

UltraGrade — плагин цветокоррекции для Adobe After Effects. В Effect Controls доступны Primaries, цветовые колёса, RGB и Selective Curves, Midtone Detail и зерно.

В версии 0.6.4 режим **Auto (Project)** подхватывает рабочее пространство проекта из OCIO или ICC. ACEScg, sRGB и Linear sRGB можно выбрать вручную. **Vibrance** регулирует насыщенность приглушённых цветов. Пипетка **Sample color** добавляет точки к выбранной селективной кривой. **Color Warper** меняет оттенок и насыщенность узлами анимируемой сетки.

## До и после

Слева исходный синтетический кадр, справа обработка в UltraGrade.

**Vibrance**

![Сравнение кадра до и после Vibrance](assets/vibrance.png)

**Color Warper**

![Сравнение кадра до и после Color Warper](assets/color-warper.png)

## Загрузка

В [Releases](https://github.com/whyqssx/UltraGrade/releases) ищите `UltraGrade-0.6.4-macOS-Windows.zip`. Сборка 0.6.4 сейчас находится в черновике. Черновики в Releases видны сопровождающим с правом записи.

| Платформа | Какую сборку выбрать |
| --- | --- |
| macOS 14+ на Apple Silicon | `macos-arm64/ACESGrade.plugin` с Metal и CPU |
| Windows x64 | `windows-x64/cpu/UltraGrade.aex` для рендера на CPU |
| Windows x64 с NVIDIA Blackwell (SM 12.0) | `windows-x64/cuda-preview/UltraGrade.aex` для экспериментального CUDA-рендера с переходом на CPU |

Для проверки загрузки сравните SHA-256 ZIP с [контрольной суммой](UltraGrade-0.6.4-macOS-Windows.zip.sha256). На macOS используйте `shasum -a 256 UltraGrade-0.6.4-macOS-Windows.zip`. В PowerShell используйте `Get-FileHash .\UltraGrade-0.6.4-macOS-Windows.zip -Algorithm SHA256`.

## Установка

Закройте After Effects и распакуйте ZIP. Если UltraGrade или ACES Grade уже установлен, замените прежнюю копию, чтобы в After Effects был один экземпляр эффекта.

- **macOS.** Скопируйте `ACESGrade.plugin` в `~/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/ACESGrade/`. При необходимости создайте папку. Сборка имеет подпись ad hoc и ожидает нотариализации Apple.
- **Windows.** Скопируйте один выбранный `UltraGrade.aex` в `C:\Program Files\Adobe\Common\Plug-ins\7.0\MediaCore\UltraGrade\`. Для записи в Program Files могут потребоваться права администратора.

Откройте After Effects и найдите **UltraGrade** в **Effect → Color Correction**.

## Статус проверки

Сборка macOS прошла тесты с реальным Metal на Apple M4 Pro. Обе нативные Windows-сборки прошли тесты ядра и тестового хоста. Загрузку этих сборок в After Effects и рендер CUDA внутри AE ещё предстоит проверить.

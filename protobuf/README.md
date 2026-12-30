# Приложение. Схема protobuf для voice-agent 44.90

[Оглавление протокола](../README.md) · [§5. Речь по gRPC](../grpc-speech.md) · [§6. Состояние клиента](../state.md) · [§7. Ответы сервера](../responses.md)

Для сборки gRPC-сервера используйте [service.proto](service.proto) как точку входа.
Он импортирует сообщения запросов и ответов. Порядок обмена описан в
[§5](../grpc-speech.md). Корень импорта для всех файлов — каталог `protobuf/`.

## Сервисы и методы

Пакет сервисов — `vk.voice.grpc.front.v1.service`. Схема сообщений одинакова
у Мини, Про, Capsule-14 и Capsule-15 версии 44.90. Объявления сервисов
восстановлены по [путям RPC и направлениям потоков](../grpc-speech.md#методы-и-метаданные)
в клиенте.

| Метод | Клиент отправляет | Сервер возвращает |
| --- | --- | --- |
| `ClientProbe.AuthReady` | Один `AuthReadyRequest` | Один `AuthReadyResponse` |
| `Phrase.Speech` | Поток `SpeechRequest` | Поток `SpeechResponse` |
| `Phrase.GetResult` | Один `GetResultRequest` | Поток `GetResultResponse` |

При `finish.result` и `refuse_tts=false` клиент запрашивает результат по
[HTTP](../responses.md#форматы-ответов). Использование `Phrase.GetResult`
для этой операции в 44.90 не подтверждено.

## Файлы сообщений

В 12 файлах VK описаны 67 сообщений
с учётом вложенных, 158 полей, 6 групп `oneof` и 5 перечислений.
Значения `go_package` сохранены из описаний сообщений клиента. Они задают
пакеты для генерации кода на Go. Для сборки схемы достаточно `protoc`
и стандартных импортов.

Все пути в таблице указаны относительно `vk/voice/grpc/front/v1/`.

| Файл | Что описывает |
| --- | --- |
| [api/phrase/speech.proto](vk/voice/grpc/front/v1/api/phrase/speech.proto) | Варианты `SpeechRequest` и `SpeechResponse`, параметры и этапы обмена |
| [api/phrase/result.proto](vk/voice/grpc/front/v1/api/phrase/result.proto) | Пустые сообщения запроса и ответа `GetResult` |
| [api/client_probe/auth_ready.proto](vk/voice/grpc/front/v1/api/client_probe/auth_ready.proto) | Пустые сообщения запроса и ответа `AuthReady` |
| [model/options/request.proto](vk/voice/grpc/front/v1/model/options/request.proto) | Параметры клиента, диалога, инфраструктуры, почты, телефонии, аудио и ключевого слова |
| [model/phrase_commands/commands.proto](vk/voice/grpc/front/v1/model/phrase_commands/commands.proto) | Команды и их группировку в `CommandsBundle` через `google.protobuf.Any` |
| [model/client/state.proto](vk/voice/grpc/front/v1/model/client/state.proto) | Состояние клиента, в том числе `PlatformSpecific.Capsula`, уведомления и ход выполнения фразы |
| [model/client/player_data.proto](vk/voice/grpc/front/v1/model/client/player_data.proto) | Громкость, источник воспроизведения, метаданные и позицию трека |
| [model/client/media_state.proto](vk/voice/grpc/front/v1/model/client/media_state.proto) | Перечисление `MediaState` |
| [model/client/geo.proto](vk/voice/grpc/front/v1/model/client/geo.proto) | Координаты `Coords` |
| [model/client/device.proto](vk/voice/grpc/front/v1/model/client/device.proto) | Серийный номер, версию и марку устройства в `DeviceInfo` |
| [model/client/client_data.proto](vk/voice/grpc/front/v1/model/client/client_data.proto) | JSON в `ClientData.json` |
| [model/client/capabilities.proto](vk/voice/grpc/front/v1/model/client/capabilities.proto) | JSON в `ClientCapabilities.json` |

При реализации сервера сохраняйте имена пакетов, вложенность сообщений,
номера, типы и повторяемость полей, варианты `oneof` и зарезервированные номера.
Различайте отсутствующую обёртку и переданный ноль, например в `PlayerData.volume`.
Поля `bytes` содержат исходные байты. В `ClientData`, `ClientCapabilities` и
`Notification` поле `json` хранит байты JSON. Наличие типов Android и iOS
в общей схеме не подтверждает, что колонка их отправляет.

## Сборка набора дескрипторов

Понадобится `protoc` со стандартными импортами `google/protobuf/any.proto`
и `google/protobuf/wrappers.proto`. Запустите команды из корня репозитория.

```sh
cd protobuf
out=$(mktemp -d)
protoc -I . --include_imports --descriptor_set_out="$out/voice-agent.pb" service.proto
```

Если `protoc` не находит стандартные импорты, добавьте второй параметр
`-I` с путём к каталогу, содержащему `google/protobuf/`. Файл
`$out/voice-agent.pb` включает восстановленные сервисы и все их зависимости.

<div align="center">

<img src="assets/logo.png" width="128" alt="Pulsar">

# Pulsar

**Программа для проверки и ухода за компьютером на Windows. Один файл, ставить не нужно.**

[![Версия](https://img.shields.io/badge/версия-18.3-ff8a3d?style=for-the-badge)](https://github.com/Baton4Bl/pulsar-releases/raw/main/Pulsar.exe)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=for-the-badge&logo=windows&logoColor=white)](#установка)
[![Бесплатно](https://img.shields.io/badge/бесплатно-3fb950?style=for-the-badge)](#вопросы)
[![Discord](https://img.shields.io/badge/Discord-сервер-5865f2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EDJ5csV7hh)

### [Скачать Pulsar.exe](https://github.com/Baton4Bl/pulsar-releases/raw/main/Pulsar.exe) · [Сайт](https://pulsar.wisp.uno) · [Discord](https://discord.gg/EDJ5csV7hh)

<img src="screens/01-live-pc.png" width="860" alt="Живой ПК: схема компьютера с температурами и вентиляторами">

</div>

## Что это

Pulsar показывает, что происходит в компьютере: температуры, нагрузку, состояние дисков. Если ПК тормозит, греется или вылетает, помогает понять почему. Запускается одним файлом, сам ничего не устанавливает и сообщает, когда выходит новая версия.

Основное бесплатно. Обновление драйверов и оптимизация Windows открываются по ключу «Премиум».

## Что нового в 18.3

Проверка памяти, подключения программ, приоритет и ядра, план питания, тест колонок, пароли Wi-Fi, копия драйверов, файл hosts, настройки NVIDIA, понятная оптимизация, защита и откат; исправлены управление вентиляторами и подвисания.

## Что умеет

| Раздел | Что внутри |
|---|---|
| Главная | оценка состояния ПК, проверка за минуту, «Живой ПК» (схема компьютера с температурами), экранное время, отчёт о ПК |
| Игры | замер FPS, аудит FPS (что мешает), «Потянет ли игру», игровой режим, настройки графики (профили и драйвер NVIDIA), оверлей, итоги года |
| Датчики | температуры, частоты, мощность, вентиляторы и их кривые, блок питания, уведомления, датчики на телефоне |
| Диски | S.M.A.R.T., скорость, восстановление удалённых файлов |
| Сеть | какие программы выходят в интернет и блокировка, пароли сохранённых сетей Wi‑Fi, задержки, DNS |
| Тесты | нагрузка на процессор и видеокарту, проверка оперативной памяти с перезагрузкой, оценка ПК, история |
| Б/у ПК | проверка подержанного компьютера перед покупкой |
| Проблемы | «Почему тормозит?», процессы (приоритет и ядра), Доктор Windows, сбои, загрузка Windows, сон и пробуждение, поиск майнеров |
| Обслуживание | очистка, программы и автозагрузка, установка программ, драйверы и их копия, файл hosts |

Перед важными изменениями Pulsar предупреждает и сохраняет точку отката, чтобы всё можно было вернуть.

## Скриншоты

<table>
<tr>
<td width="50%"><img src="screens/02-sensors.png" alt="Датчики"><br><sub><b>Датчики.</b> Температуры, частоты и нагрузка в реальном времени.</sub></td>
<td width="50%"><img src="screens/03-games.png" alt="Мои игры"><br><sub><b>Мои игры.</b> FPS до и после настройки.</sub></td>
</tr>
<tr>
<td width="50%"><img src="screens/04-can-run.png" alt="Потянет ли игру"><br><sub><b>Потянет ли игру.</b> Проверка по железу вашего ПК.</sub></td>
<td width="50%"><img src="screens/05-fps-audit.png" alt="Аудит FPS"><br><sub><b>Аудит FPS.</b> Что мешает играм и как это исправить.</sub></td>
</tr>
<tr>
<td width="50%"><img src="screens/06-graphics.png" alt="Настройки графики"><br><sub><b>Настройки графики.</b> Профили для игр и драйвер NVIDIA.</sub></td>
<td width="50%"><img src="screens/07-stability.png" alt="Тесты стабильности"><br><sub><b>Тесты стабильности.</b> Нагрузка, температуры, итоги.</sub></td>
</tr>
<tr>
<td width="50%"><img src="screens/08-drivers.png" alt="Драйверы"><br><sub><b>Драйверы.</b> Что установлено и насколько устарело.</sub></td>
<td width="50%"><img src="screens/09-connections.png" alt="Подключения"><br><sub><b>Подключения.</b> Какие программы выходят в интернет.</sub></td>
</tr>
</table>

<sub>На скриншотах примерные данные. У вас будут цифры вашего компьютера.</sub>

## Установка

1. Скачайте [Pulsar.exe](https://github.com/Baton4Bl/pulsar-releases/raw/main/Pulsar.exe) или архив [Pulsar-18.3.zip](https://github.com/Baton4Bl/pulsar-releases/raw/main/Pulsar-18.3.zip).
2. Запустите файл. Ставить ничего не нужно.
3. Если Windows показывает окно SmartScreen, нажмите «Подробнее», потом «Выполнить в любом случае». Почему так, написано ниже.

Нужна Windows 10 или 11, 64-бит. Для датчиков, драйверов и части настроек нужны права администратора. Pulsar попросит их сам.

## Безопасность

У Pulsar нет платной цифровой подписи, а работает он с датчиками, драйверами и настройками Windows. Поэтому SmartScreen или отдельные антивирусы иногда ругаются на файл. Обычно это ложные срабатывания.

Проверить файл можно самому:

- **Контрольная сумма.** Win + X, «Терминал», команда `Get-FileHash "$env:USERPROFILE\Downloads\Pulsar.exe"`. Значение Hash должно совпасть с тем, что записано в [`Pulsar.exe.sha256`](Pulsar.exe.sha256).
- **VirusTotal.** Загрузите файл на [virustotal.com](https://www.virustotal.com) и посмотрите отчёт.
- Подробнее: https://pulsar.wisp.uno/security/

Данные о вашем компьютере Pulsar без вашего согласия никуда не отправляет.

## Вопросы

**Это бесплатно?** Основное да. Часть возможностей открывается по ключу «Премиум».

**Куда писать об ошибках и пожеланиях?** В [Discord](https://discord.gg/EDJ5csV7hh) или на почту pulsar.pc.app@gmail.com.

**Где сайт?** https://pulsar.wisp.uno

---

<details>
<summary>English</summary>

**Pulsar** is a free Windows tool for checking and maintaining your PC. It runs from a single file, needs no installation and updates itself.

- temperatures, load, fans and power in real time;
- drive health (S.M.A.R.T.), RAM and GPU stress tests, memory test with a reboot;
- finding why a PC is slow or crashes;
- game FPS measurement, FPS audit, "Can I run it?" check, graphics settings;
- drivers, startup, cleanup, network connections;
- a restore point and a warning before important changes.

Version **18.3** · Windows 10 / 11 (64-bit) · [Download](https://github.com/Baton4Bl/pulsar-releases/raw/main/Pulsar.exe) · [Website](https://pulsar.wisp.uno/en) · [Discord](https://discord.gg/EDJ5csV7hh)

The file is not code-signed, so SmartScreen or some antivirus engines may warn about it. You can check it with the SHA-256 in [`Pulsar.exe.sha256`](Pulsar.exe.sha256) and on [VirusTotal](https://www.virustotal.com).

</details>

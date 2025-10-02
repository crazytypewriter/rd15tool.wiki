### Как настроить WAN на 4-м порту с тэгированным VLAN 3 на BE6500

Будем исходить из того что в текущей конфигурации порт 4 (LAN4, switch-порт 1) привязан к VLAN 4 (не тэгированный) и используется для WAN через `eth1.4`.
Инача говоря - вы воткнули в порт роутера с цифрой 4 - провайдерский кабель и в интерфейсе роутера вручную установили 4ый порт для wan.
VLAN 3 сейчас используется для порта 3 (LAN3, switch-порт 2) как не тэгированный для LAN через `eth1.3`, а для МГТС как раз нужен vlan 3.

Чтобы сделать WAN на порту 4 **только с тэгированным VLAN 3** (trunk-режим: порт отправляет/получает трафик с тегом VID 3 для WAN, без поддержки untagged трафика на этом порту), нужно:
- Освободить VLAN 3, переместив LAN3 на новый VLAN (например, 5).
- Перенести WAN на VLAN 3 с тэгированием на порту 4.
- Синхронизировать с port_map.

Таким образом мы получим:
- Входящий тэгированный VID 3 от провайдера попадёт на WAN-интерфейс (DHCP клиент получит IP).
- Исходящий трафик от роутера уйдёт на порт 4 тэгированный VID 3.
- Не тэгированный трафик на порту 4 будет игнорироваться.

**Важно**: QinQ-режим (edge для порта 1) добавит/удалит S-tag автоматически. Если провайдер шлёт уже тэгированный VID 3 и вы не хотите двойное тэгирование, измените роль порта 1 на 'core' (см. опцию ниже).

#### Шаг 1: Резервная копия
Сначала сделайте бэкап:
```
cp /etc/config/network /etc/config/network.bak
cp /etc/config/port_map /etc/config/port_map.bak
```

#### Шаг 2: Изменения в `/etc/config/network`
Отредактируйте файл (`vim /etc/config/network`).

1. **Освободите VLAN 3 для LAN3 (порт 3, switch-порт 2)**:
    - Найдите секцию `config switch_vlan 'vlan3'` и измените на VLAN 5:
      ```
      config switch_vlan 'vlan5'  # Измените имя секции с 'vlan3' на 'vlan5'
          option device 'switch1'
          option ports '2 0t'  # Остаётся как есть
          option vlan '5'      # Новый VID
          option vid '5'
      ```
    - Измените default_stag_vid для port_id '2' (найдите секцию `config switch_ext 'svid_2'`):
      ```
      config switch_ext 'svid_2'
          option device 'switch1'
          option name 'PortvlanDefaultSvid'
          option port_id '2'
          option default_stag_vid '5'  # Было '3'
      ```
    - В секции `config interface 'lan'` замените `eth1.3` на `eth1.5`:
      ```
      option ifname 'eth0.1 eth0.2 eth1.5'  # Замените eth1.3 на eth1.5
      ```
    - Замените секцию `config interface 'eth1_3'` на:
      ```
      config interface 'eth1_5'
          option ifname 'eth1.5'
      ```
      (Удалите старую `eth1_3`.)

2. **Настройте WAN на VLAN 3 тэгированный для порта 4 (switch-порт 1)**:
    - Найдите секцию `config switch_vlan 'vlan4'` и измените на VLAN 3 с тэгированием:
      ```
      config switch_vlan 'vlan3'  # Измените имя секции с 'vlan4' на 'vlan3'
          option device 'switch1'
          option ports '1t 0t'     # '1t' — тэгированный на порту 1 (switch-порт 1)
          option vlan '3'
          option vid '3'
      ```
    - Измените default_stag_vid для port_id '1' (найдите секцию `config switch_ext 'svid_1'`):
      ```
      config switch_ext 'svid_1'
          option device 'switch1'
          option name 'PortvlanDefaultSvid'
          option port_id '1'
          option default_stag_vid '3'  # Было '4'
      ```
    - В секции `config interface 'wan'` замените ifname:
      ```
      option ifname 'eth1.3'  # Было 'eth1.4'
      ```
    - В секции `config interface 'wan6'` замените ifname:
      ```
      option ifname 'eth1.3'  # Было 'eth1.4'
      ```
    - Замените секцию `config interface 'eth1_4'` на:
      ```
      config interface 'eth1_3'
          option ifname 'eth1.3'
      ```
      (Удалите старую `eth1_4`.)

3. **Опционально: Отключите QinQ-добавление для чистого тэгирования (если провайдер шлёт уже tagged VID 3)**:
    - Найдите секцию `config switch_ext` для PortvlanQinqRole port_id '1' и измените:
      ```
      config switch_ext
          option device 'switch1'
          option name 'PortvlanQinqRole'
          option port_id '1'
          option qinq_role 'core'  # Было 'edge' — теперь не добавляет/удаляет S-tag
      ```
    - Это сделает порт 4 "прозрачным" для тегов: входящий tagged 3 пройдёт как есть на eth1.3 без изменений.

#### Шаг 3: Изменения в `/etc/config/port_map`
Отредактируйте файл (`vi /etc/config/port_map`).

- Для порта 3 (LAN3): Измените vid и ifname:
  ```
  config port '3'
      option service 'lan'
      option speed '2.5G'
      option link_mode '0'
      option switch 'switch1'
      option cpu_port '0'
      option phy_id '2'
      option base_iface 'eth1'
      option type 'eth'
      option label 'LAN3'
      option vid '5'        # Было '3'
      option ifname 'eth1.5' # Было 'eth1.3'
  ```

- Для порта 4 (LAN4/WAN): Обновите vid (если нужно) и ifname:
  ```
  config port '4'
      option speed '2.5G'
      option link_mode '0'
      option switch 'switch1'
      option cpu_port '0'
      option phy_id '1'
      option base_iface 'eth1'
      option type 'eth'
      option label 'LAN4'
      option vid '3'         # Уже так, но подтвердите
      option ifname 'eth1.3' # Было 'eth1.4'
      option service 'wan'
  ```

#### Шаг 4: Проверяем
1. Сохраните файлы и сделайте полный рестарт:
   `reboot`.

2. Проверьте статус:
    - `ifconfig eth1.3` увидите eth1.3 с IP от DHCP (WAN).
    - `swconfig dev switch1 show` — проверьте VLAN: порт 1 (phy 1) должен быть в VLAN 3 с 't' (tagged).

#### Возможные проблемы
- **Конфликт VLAN**: Если VLAN 5 уже используется, нужно выбрать другой (например, 6). Убедится, что vid уникален.
- **QinQ мешает**: Если трафик не проходит, используйте опцию 'core' (шаг 2.3).
- **Нет интернета**: Убедитесь, что MAC в wan (50:88:11:5d:9c:55) правильный (провайдера может фильтровать по маку).
- Если что-то не работает, восстановите файлы из .bak и перезагрузите роутер.
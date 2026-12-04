# Структура базы

Один файл SQLite — `catalog.db`. В нём три части:

- **каталог**: `component` и по одной таблице характеристик на категорию;
- **испытания**: `motor_test`, `esc_test`, `battery_test`, `flight_test` — заполняются по
  результатам реальных испытаний, в задании их заполнять не нужно;
- **сборки**: `build`, `build_item`, `build_revision`, `build_calculation`,
  `aircraft_shadow` — их заполняет конфигуратор, а не человек.

Категории хранятся в таблице `category`, а не в коде. Характеристики каждой категории
лежат в отдельной таблице: мотор — в `motor_spec`, регулятор — в `esc_spec`, камера — в
`camera_spec`. Поэтому запросы типизированы, ограничения работают на уровне колонок, а
ошибку вроде «тяга записана в поле напряжения» не пропустит база.

Общие поля вынесены в `component`, чтобы не дублировать их в каждой таблице.

## category

| Колонка | Тип | Что это |
|---|---|---|
| `code` | TEXT, PK | код категории, например `motor` |
| `name` | TEXT | название для интерфейса |
| `group_name` | TEXT | группа: airframe, propulsion, control, navigation, video, radio, power, payload, compute, misc |
| `spec_table` | TEXT | таблица характеристик этой категории |

Категории:

| Группа | Категории |
|---|---|
| airframe | `frame`, `landing_gear` |
| propulsion | `motor`, `esc`, `propeller`, `battery` |
| control | `flight_controller`, `receiver`, `servo` |
| navigation | `gps`, `compass`, `rangefinder`, `airspeed_sensor`, `optical_flow` |
| video | `camera`, `gimbal`, `vtx`, `antenna` |
| radio | `telemetry_radio` |
| power | `power_module`, `bec`, `connector`, `wire` |
| payload | `payload` |
| compute | `companion_computer` |
| misc | `buzzer`, `led`, `other` |

## component

Одна строка — одна деталь.

| Колонка | Тип | Обязательна | Что это |
|---|---|---|---|
| `id` | INTEGER, PK | да | автоинкремент |
| `category` | TEXT | да | ссылка на `category.code` |
| `manufacturer` | TEXT | да | производитель |
| `model` | TEXT | да | модель |
| `version` | TEXT | да | ревизия железа; по умолчанию `unknown` |
| `weight_g` | REAL | нет | масса, г; больше 0 |
| `length_mm` | REAL | нет | длина, мм |
| `width_mm` | REAL | нет | ширина, мм |
| `height_mm` | REAL | нет | высота, мм |
| `notes` | TEXT | нет | комментарий |

`UNIQUE (category, manufacturer, model, version)` — одна и та же деталь не дублируется.

## Таблицы характеристик

В каждой таблице есть `component_id INTEGER PRIMARY KEY REFERENCES component(id)`, то
есть строка характеристик ровно одна на деталь и удаляется вместе с ней.

| Таблица | Категория | Колонки |
|---|---|---|
| `frame_spec` | `frame` | wheelbase_mm REAL, max_prop_in REAL, material TEXT, arm_thickness_mm REAL, fc_mount TEXT, motor_mount TEXT, frame_type TEXT, foldable INTEGER |
| `motor_spec` | `motor` | kv INTEGER, motor_type TEXT, poles INTEGER, cells_min INTEGER, cells_max INTEGER, max_current_a REAL, max_power_w REAL, max_thrust_g REAL, resistance_mohm REAL, idle_current_a REAL, shaft_diameter_mm REAL, mount_pattern TEXT, connector TEXT |
| `esc_spec` | `esc` | continuous_a REAL, burst_a REAL, cells_min INTEGER, cells_max INTEGER, bec_v REAL, bec_a REAL, firmware TEXT, protocol TEXT, connectors TEXT |
| `propeller_spec` | `propeller` | diameter_in REAL, pitch_in REAL, blades INTEGER, material TEXT, shaft_mm REAL, max_rpm REAL, rotation TEXT, prop_type TEXT |
| `battery_spec` | `battery` | chemistry TEXT, cells INTEGER, capacity_mah INTEGER, voltage_nominal_v REAL, c_rating REAL, max_current_a REAL, max_charge_c REAL, connector TEXT |
| `flight_controller_spec` | `flight_controller` | mcu TEXT, imu TEXT, barometer TEXT, firmware TEXT, min_voltage_v REAL, max_voltage_v REAL, features TEXT, uart_count INTEGER, i2c_count INTEGER, can_count INTEGER, blackbox INTEGER |
| `receiver_spec` | `receiver` | protocol TEXT, channels INTEGER, frequency TEXT, telemetry INTEGER, diversity INTEGER, connector TEXT |
| `gps_spec` | `gps` | gnss TEXT, channels INTEGER, accuracy_m REAL, compass INTEGER, update_rate_hz REAL, interface TEXT |
| `compass_spec` | `compass` | chip TEXT, interface TEXT, accuracy_deg REAL |
| `camera_spec` | `camera` | resolution_mp REAL, sensor TEXT, lens_mm REAL, fov_deg REAL, interface TEXT, video_format TEXT, recording INTEGER |
| `gimbal_spec` | `gimbal` | axes INTEGER, payload_g REAL, min_voltage_v REAL, max_voltage_v REAL, interface TEXT, stabilization TEXT |
| `vtx_spec` | `vtx` | power_mw REAL, frequency TEXT, channels INTEGER, protocol TEXT, connector TEXT, smart_audio INTEGER |
| `telemetry_radio_spec` | `telemetry_radio` | frequency TEXT, power_mw REAL, range_km REAL, protocol TEXT, connector TEXT, diversity INTEGER |
| `antenna_spec` | `antenna` | gain_dbi REAL, frequency TEXT, polarization TEXT, connector TEXT, antenna_type TEXT |
| `servo_spec` | `servo` | torque_kgcm REAL, speed_s_60 REAL, voltage_v REAL, gear_material TEXT, connector TEXT, servo_type TEXT |
| `power_module_spec` | `power_module` | min_voltage_v REAL, max_voltage_v REAL, max_current_a REAL, bec_v REAL, bec_a REAL, voltage_sensor INTEGER, current_sensor INTEGER |
| `bec_spec` | `bec` | min_voltage_v REAL, max_voltage_v REAL, output_v REAL, current_a REAL, outputs INTEGER |
| `payload_spec` | `payload` | payload_type TEXT, capacity TEXT, interface TEXT, power_w REAL |
| `companion_computer_spec` | `companion_computer` | cpu TEXT, ram_gb REAL, storage_gb REAL, os TEXT, min_voltage_v REAL, max_voltage_v REAL, gpio_count INTEGER |
| `rangefinder_spec` | `rangefinder` | range_m REAL, technology TEXT, interface TEXT, update_rate_hz REAL |
| `airspeed_sensor_spec` | `airspeed_sensor` | range_pa REAL, accuracy_pa REAL, interface TEXT |
| `optical_flow_spec` | `optical_flow` | range_m REAL, interface TEXT, resolution TEXT |
| `buzzer_spec` | `buzzer` | voltage_v REAL, volume_db REAL, buzzer_type TEXT |
| `led_spec` | `led` | voltage_v REAL, color TEXT, current_ma REAL, led_type TEXT |
| `landing_gear_spec` | `landing_gear` | gear_type TEXT, height_mm REAL, material TEXT, foldable INTEGER |
| `connector_spec` | `connector` | connector_type TEXT, pins INTEGER, max_current_a REAL, gender TEXT |
| `wire_spec` | `wire` | gauge_awg INTEGER, length_mm REAL, max_current_a REAL, color TEXT |

Для `other` используется `other_attribute`: `component_id`, `key`, `value`, первичный
ключ `(component_id, key)`. Туда попадает всё, для чего пока нет отдельной категории.

## Испытания

Испытания проводятся отдельно, на стенде и в полёте. В задании эти таблицы создаются
пустыми: их заполняют по результатам испытаний, а не при наполнении каталога.

### motor_test

Одна строка — одна измеренная точка.

| Колонка | Тип | Обязательна | Что это |
|---|---|---|---|
| `id` | INTEGER, PK | да | автоинкремент |
| `motor_id` | INTEGER | да | ссылка на `component.id`, категория `motor` |
| `propeller_id` | INTEGER | нет | ссылка на `component.id`, категория `propeller` |
| `voltage_v` | REAL | да | напряжение, В; больше 0 |
| `throttle_pct` | INTEGER | да | газ, %; 0–100 |
| `thrust_g` | REAL | нет | тяга, г |
| `current_a` | REAL | нет | ток, А |
| `power_w` | REAL | нет | мощность, Вт |
| `rpm` | REAL | нет | обороты |
| `efficiency_g_w` | REAL | нет | эффективность, г/Вт |
| `temperature_c` | REAL | нет | температура, °C |
| `notes` | TEXT | нет | комментарий |
| `measured_at` | TEXT | нет | дата измерения |

Уникальность: `(motor_id, propeller_id, voltage_v, throttle_pct)`. Если пропеллер не
указан, он считается отдельным значением.

### esc_test

| Колонка | Тип | Обязательна | Что это |
|---|---|---|---|
| `id` | INTEGER, PK | да | автоинкремент |
| `esc_id` | INTEGER | да | ссылка на `component.id`, категория `esc` |
| `motor_id` | INTEGER | нет | ссылка на `component.id`, категория `motor` |
| `voltage_v` | REAL | да | напряжение, В; больше 0 |
| `throttle_pct` | INTEGER | да | газ, %; 0–100 |
| `current_a` | REAL | нет | ток, А |
| `rpm` | REAL | нет | обороты |
| `temperature_c` | REAL | нет | температура, °C |
| `notes` | TEXT | нет | комментарий |
| `measured_at` | TEXT | нет | дата измерения |

Уникальность: `(esc_id, motor_id, voltage_v, throttle_pct)`.

### battery_test

| Колонка | Тип | Обязательна | Что это |
|---|---|---|---|
| `id` | INTEGER, PK | да | автоинкремент |
| `battery_id` | INTEGER | да | ссылка на `component.id`, категория `battery` |
| `load_a` | REAL | нет | ток нагрузки, А |
| `discharge_rate_c` | REAL | нет | разряд, C |
| `capacity_measured_mah` | INTEGER | нет | измеренная ёмкость, мА·ч |
| `voltage_start_v` | REAL | нет | напряжение в начале, В |
| `voltage_end_v` | REAL | нет | напряжение в конце, В |
| `internal_resistance_mohm` | REAL | нет | внутреннее сопротивление, мОм |
| `temperature_c` | REAL | нет | температура, °C |
| `cycles` | INTEGER | нет | номер цикла на момент испытания |
| `notes` | TEXT | нет | комментарий |
| `measured_at` | TEXT | нет | дата измерения |

Уникальность: `(battery_id, load_a, measured_at)`.

### flight_test

Одна строка — один полёт.

| Колонка | Тип | Обязательна | Что это |
|---|---|---|---|
| `id` | INTEGER, PK | да | автоинкремент |
| `aircraft_ref` | TEXT | да | обозначение борта |
| `build_id` | INTEGER | нет | ссылка на `build.id`, если полёт на сборке из конфигуратора |
| `duration_s` | INTEGER | нет | длительность, с |
| `distance_m` | REAL | нет | пройденное расстояние, м |
| `max_altitude_m` | REAL | нет | максимальная высота, м |
| `max_speed_ms` | REAL | нет | максимальная скорость, м/с |
| `energy_wh` | REAL | нет | израсходованная энергия, Вт·ч |
| `wind_ms` | REAL | нет | ветер, м/с |
| `result` | TEXT | нет | `pass`, `fail` или короткий вывод |
| `notes` | TEXT | нет | комментарий |
| `measured_at` | TEXT | нет | дата полёта |

Уникальность: `(aircraft_ref, measured_at)`.

## build и остальное

Эти таблицы заполняет конфигуратор, в задании их трогать не нужно.

| Таблица | Колонки |
|---|---|
| `build` | id, name, purpose, notes |
| `build_item` | id, build_id, component_id, quantity, position, notes |
| `build_revision` | id, build_id, revision_no, snapshot_json, notes |
| `build_calculation` | id, build_revision_id, engine_version, inputs_hash, result_json |
| `aircraft_shadow` | id, aircraft_ref, build_revision_id, as_built_json, firmware_json, effective_from, recorded_at, notes |

`snapshot_json`, `result_json`, `as_built_json` и `firmware_json` — снимки, а не рабочая
структура каталога. Каталог полностью табличный.

## Ограничения

- `PRAGMA foreign_keys = ON` — иначе SQLite не проверяет ссылки.
- Числовые поля, кроме явно нулевых (`idle_current_a`, `power_w`, `volume_db`), больше 0.
- `cells_max >= cells_min`, `max_voltage_v >= min_voltage_v` — проверяются на уровне строки.
- `foldable`, `telemetry`, `diversity`, `compass`, `blackbox`, `recording`,
  `smart_audio`, `voltage_sensor`, `current_sensor` — `0` или `1`.
- У детали должна быть ровно одна строка характеристик в таблице своей категории.
- В таблицах испытаний ссылки должны указывать на компоненты своей категории; в задании
  таблицы испытаний остаются пустыми.
- Неизвестное значение — `NULL`, а не `0`, `"unknown"` или догадка.

## Проверка

Эти запросы работают на таблицах и не требуют представлений.

```sql
-- повтворения
SELECT category, manufacturer, model, version, COUNT(*) AS n
FROM component
GROUP BY category, LOWER(manufacturer), LOWER(model), LOWER(version)
HAVING n > 1;

-- пустые обязательные поля
SELECT id, category, manufacturer, model
FROM component
WHERE manufacturer IS NULL OR trim(manufacturer) = ''
   OR model IS NULL OR trim(model) = '';

-- детали без массы (не ошибка - предупржение)
SELECT id, category, manufacturer, model
FROM component
WHERE weight_g IS NULL;

-- испытание связано не с тем компонентом
SELECT t.id, t.motor_id, t.propeller_id
FROM motor_test t
LEFT JOIN component m ON m.id = t.motor_id
LEFT JOIN component p ON p.id = t.propeller_id
WHERE m.category IS NOT 'motor'
   OR (t.propeller_id IS NOT NULL AND p.category IS NOT 'propeller');

-- сколько деталей по категориям
SELECT category, COUNT(*) AS components
FROM component
GROUP BY category;
```

Первые два запроса должны вернуть пустой результат. Детали без массы — нормальны, если
производитель массу не указал: оставь `NULL` и напиши об этом в отчёте.

Запрос по `motor_test` проверяет связи в испытаниях. В задании таблицы испытаний пустые,
поэтому он тоже должен вернуть пустой результат.

Полную проверку — есть ли у каждой детали строка характеристик и не лежат ли они не в
той таблице — делает mentor.

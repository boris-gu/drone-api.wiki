Welcome to the drone-api wiki!
# Описание API
Здесь описываются классы API, их параметры и методы

## Drone_api
Класс управления БпЛА

### Методы
**`Drone_api(allowable_error, redefine_zero_point)`** - создание объекта. Объявляются необходимые переменные, активируется ROS.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`allowable_error:float=0.5` - координата в метрах  
&ensp;&ensp;`redefine_zero_point:bool=False` - координата в метрах

**`start()`** - переход дрона в режим OFFBOARD, ARMING. После этой команды дрон готов принимать команды.

**`stop()`** - прекращение работы дрона, выход из режима OFFBOARD и DISARMING. Если на момент вызова метода дрон находится в воздухе, то он начнет посадку. В конце скрипта вызывать команду не обязательно, т.к. эти действия выполнятся автоматически.

**`sleep(time:float)`** - останавливает работу скрипта на заданное количество секунд.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`time:float` - время в секундах

**`is_shutdown()`** - _return True/False_, проверка, если ли еще связь с ROS.

**`get_local_pose()`** - _return x, y, z, roll, pitch, yaw_, возвращает локальные координаты дрона в метрах и углы roll, pitch, yaw в радианах.  
<p align="center">
<img src=https://raw.githubusercontent.com/boris-gu/drone-api/master/wiki_img/Drone.png width=400 alt="Drone"/>
</p>

**`set_local_pose(x, y, z, yaw, yaw_head_first)`** - установить локальную позицию дрона. Если какой-то параметр не задан, то устанавливается значение предыдущей команды.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`x:float=None` - координата в метрах  
&ensp;&ensp;`y:float=None` - координата в метрах  
&ensp;&ensp;`z:float=None` - координата в метрах  
&ensp;&ensp;`yaw:float=None` - угол в радианах  
&ensp;&ensp;`yaw_head_first:bool=False` - если True, то голова дрона повернута в сторону точки. Конфликтует с параметром `yaw`, использовать только один из них

**`get_global_pose(alt_type)`** - _return latitude, longitude, altitude_, возвращает глобальные координаты дрона в метрах.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`alt_type:str='START'` - от чего будет считаться возвращаемая высота. Возможные значения: 'START' (точка старта, получаемая при вызове `start()`), 'SEA' (уровень моря), 'ELLIPSOID' (эллипсоид wgs 84)

**`set_global_pose(latitude, longitude, altitude, yaw, yaw_head_first, alt_type)`** - установить глобальную позицию дрона. Если какой-то параметр не задан, то устанавливается значение предыдущей команды.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`latitude:float=None` - широта в градусах  
&ensp;&ensp;`longitude:float=None` - долгота в градусах  
&ensp;&ensp;`altitude:float=None` - высота в метрах  
&ensp;&ensp;`yaw:float=None` - угол в радианах  
&ensp;&ensp;`yaw_head_first:bool=False` - если True, то голова дрона повернута в сторону точки. Конфликтует с параметром `yaw`, использовать только один из них  
&ensp;&ensp;`alt_type:str='START'` - от чего будет считаться получаемая высота. Возможные значения: 'START' (точка старта, получаемая при вызове `start()`), 'SEA' (уровень моря), 'ELLIPSOID' (эллипсоид wgs 84)

**`point_is_reached()`** - _return True/False_, проверка, достигнута ли точка, заданная функцией `set_local_pose`.

**`set_velocity(x, y, z, yaw)`** - установить вектора скорости и скорость вращения по оси yaw.  
&ensp;&ensp;`x:float=0` - скорость в м/с  
&ensp;&ensp;`y:float=0` - скорость в м/с    
&ensp;&ensp;`z:float=0` - скорость в м/с  
&ensp;&ensp;`yaw:float=0` - угловая скорость в рад/с

### Атрибуты
**`allowable_error`** - _float_, параметр, отвечающий за возможную ошибку позиционирования в `point_is_reached()` - так как дрон не может находиться постоянно в одной конкретной точке, необходимо задать, какую ошибку позиционирования можно считать несущественной. Влияет на поведение установки позиции дрона с параметром `yaw_head_first=True` - по той же причине, что и в предыдущем случае, необходимо задать расстояние, на котором голова дрона перестанет следить за точкой.

**`redefine_zero_point`** - _bool_, если True, то дрон будет считать за ноль точку, где была запущен метод `start()`.


## Camera_api
Вспомогательный класс для работы с камерой и маркерами. Создание объекта не обязательно

### Методы
**`marker_cam_pose(rvec, tvec)`** - _return x, y, z, roll, pitch, yaw_, возвращает положение маркера и углы roll, pitсh, yaw относительно камеры дрона.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`rvec`, `tvec` - положение маркера, получаемое функцией библиотеки OpenCV  
<p align="center">
<img src=https://raw.githubusercontent.com/boris-gu/drone-api/master/wiki_img/Aruco.png width=400 alt="Aruco"/>
</p>

**`marker_drone_pose(rvec, tvec, camera_pose)`** - _return x, y, z, roll, pitch, yaw_, возвращает положение маркера относительно дрона (система координат дрона) и углы roll, pitсh, yaw относительно камеры дрона.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`rvec`, `tvec` - положение маркера, получаемое функцией библиотеки OpenCV  
&ensp;&ensp;`camera_pose=(0, 0, 0, 0, 0, 0)` - положение камеры относительно центра дрона. Нулевое положение - смотрит вперед. Система координат, относительно которой совершаются повороты камеры, привязана к дрону, **НЕ К КАМЕРЕ**

**`marker_local_pose(rvec, tvec, drone_pose, camera_pose)`** - _return x, y, z, roll, pitch, yaw_, возвращает положение маркера относительно дрона (система координат дрона) и углы roll, pitсh, yaw относительно камеры дрона.  
&ensp;&ensp;Параметры:  
&ensp;&ensp;`rvec`, `tvec` - положение маркера, получаемое функцией библиотеки OpenCV  
&ensp;&ensp;`drone_pose=(0, 0, 0, 0, 0, 0)` - положение дрона в локальной системе координат. Можно получить, используя `get_local_pose()`  
&ensp;&ensp;`camera_pose=(0, 0, 0, 0, 0, 0)` - положение камеры относительно центра дрона. Нулевое положение - смотрит вперед. Система координат, относительно которой совершаются повороты камеры, привязана к дрону, **НЕ К КАМЕРЕ**
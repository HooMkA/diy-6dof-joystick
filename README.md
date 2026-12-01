# DIY 6-DoF Joystick

И так, 
### Конструктив:
1. База модель Gimbal от Okuelo [Joystick gimbal by Okuelo](https://www.thingiverse.com/thing:2496028)
2. Ось twist от crashgl [Joystick Z axis by Crashgl](https://www.thingiverse.com/thing:4827110)
3. Свой кастомный корпус

### Электроника:
1. Поворотные датчики хола -- AS5600 **3 шт** на джойстик
2. Какой либо мультплексер для i2c тк у as5600 одинаковый адрес
3. Мозги -- STM32F103C8T6 или STM32F411  
   Пока не уверен  
4. Множество кнопок, пока подбираю

## Софт  
[FreeJoy](https://github.com/FreeJoy-Team/FreeJoy) или же форк [FreeJoyX](https://github.com/anpeaco/FreeJoyX) для 411 стма

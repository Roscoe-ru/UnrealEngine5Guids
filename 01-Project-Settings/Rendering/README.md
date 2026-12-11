
# Настройки рендера в UE5 

## 01. Добавление параметров настроек рендера 
Legacy Preset -> Unsaved Config  -> Add Anti-aliasing, Exr|Png|Jpg, Game Overridees
 
<img width="282" height="393" alt="image" src="https://github.com/user-attachments/assets/c3952801-387b-42de-b1cc-c89e5da08460" />




## 02. Настройка Anti-aliasing Method (Сглаживание)
Anti-Aliasing Method — отвечает за сглаживание изображения в кадре, можно добиться размытия в движении или чёткого изображения.
## 02.01  Настройка Anti-aliasing Method Motion Blur (Размытие в движении)
Для размытия в движении рекомендуется использовать нечетные числа параметра Temporal samples count от 1 до 17
<img width="877" height="373" alt="image" src="https://github.com/user-attachments/assets/e4241cc6-0581-4600-b88a-ee288a27c5d6" />


## 02.02  Настройка Anti-aliasing Method No Motion Blur (Без размытия)
Для чистого рендера без размытия движения рекомендуется использовать только параметр Spatial sample count от 1 до 17. А также изменить значение Motion Blur в Post Processing до нуля, чтобы исключить размытие в движении 
<img width="876" height="387" alt="image" src="https://github.com/user-attachments/assets/1b79a027-f4aa-4639-84ba-53241d2b3d87" />
<img width="498" height="408" alt="image" src="https://github.com/user-attachments/assets/cba09a40-d93f-4373-9f87-9c708f7ea572" />


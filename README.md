Валеев Степан Денисович Б9123-09.03.03цтэ API - REST Countries API API предоставляет информацию о странах мира: название страны код страны флаг регион столицу население API не требует ключа 
Обязательное: Navigation 2 экрана List / Search экран Detail/{id} экран Compose + Material3 Navigation Compose ViewModel UiState (Loading / Error / Empty / Success) Coroutines + Retrofit Repository между ViewModel и API Запуск запросов в viewModelScope Избранное (локально, без БД) Избранное переживает поворот экрана 
Бонусы:
Экран Favourites как отдельный route
Логирование запросов (OkHttp logging)
“Pull to refresh” / кнопка Refresh
4 работа
В Room хранится таблица избранных стран favourites (FavouriteCountryEntity):
code (ПК) — код страны
name — название
capital — столица
region — регион
population — население
flagUrl — ссылка на флаг
Сценарий:
1. Запустить приложение.
2. На экране списка стран нажать на иконку "сердечко" у нескольких стран, чтобы добавить их в избранное.
3. Перейти на экран "Избранное" и убедиться, что эти страны отображаются.
4. Закрыть приложение.
5. Повторить все с 1 шага.
![Uploading image.png…]()
![Uploading image.png…]()
![Uploading image.png…]()
![Uploading image.png…]()
![Uploading image.png…]()

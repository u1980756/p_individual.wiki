
# Pràctica 3
## 6. Modificar el funcionament del memori situat a pi_3 perquè tingui en compte el número de cartes configurat a les opcions.
En el "game_controller.js" he creat una variable que recupera el item config i si no el troba fa que per defecte el nombre de cartes sigui 2 i la dificultat 3.
<br>
Seguidament transformem la cadena de caractes(json) a un objecte JavaScript.
Mitjançant l'objecte obtingut podem obtenir el nombre de cartes i la dificultat.
![image](https://user-images.githubusercontent.com/125288094/227797536-ab8d02f5-db4e-498f-9245-f7ba41eee53e.png)

## Fer que les cartes inicialment estiguin mostrant l’ítem i passat un temps es posin en Back.
Aquí el que hem fet és realitzar un bucle que recorri totes les cartes i posi la textura de cada carta.

Després mitjançant un setTimeOut quan passi el temps indicat en la variable time amagarà les cartes ficant la textura back mitjançant un altre bucle.

![image](https://user-images.githubusercontent.com/125288094/227798030-eeab563f-2fe0-41d2-8b61-aaa3f15e9c0f.png)

Això genera un problema: En girar les cartes per mostrar-se el joc (l'observador de l'escript) detecta com si el jugador estigués jugant. Per solucionar-ho he creat una variable "booleana" que indica si el joc ha començat o no. Aquesta mitjançant un if fa que el watcher no continuï si el joc no ha començat.

![image](https://user-images.githubusercontent.com/125288094/227798152-15d80e55-cde7-48d7-98b0-376a59ca7797.png)

![image](https://user-images.githubusercontent.com/125288094/227798134-c6c33e13-11ed-43f8-8c41-d607240bc55f.png)



## Modificar el funcionament del memori situat a pi_3 perquè tingui en compte la dificultat.
Gràcies al fet que en l'apartat 6 hem recuperat el nombre de cartes i la dificultat he realitzat un if de tal manera que com més difícil menys temps per veure cartes i el multiplicador d'errors més alt és.

![image](https://user-images.githubusercontent.com/125288094/227798186-ae0bbcb9-6538-4d39-a82b-d9dc84471b7c.png)

Després per calcular la puntuació he multiplicat el nombre d'errors pel multiplicador i el nombre resultat resta al nombre 100.
![image](https://user-images.githubusercontent.com/125288094/227798204-2878cf85-f8bc-402c-8421-357dbcc26042.png)


# Pràctica 2
[https://u1980756.github.io/p_individual/pi_2/wiki.html#](https://u1980756.github.io/p_individual/pi_2/wiki.html#)
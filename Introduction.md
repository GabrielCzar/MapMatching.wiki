Esse **[Map Matching](https://en.wikipedia.org/wiki/Map_matching)** utiliza o [Graph Hooper Map Matching](https://github.com/graphhopper/map-matching) para alinhar os pontos ao mapa e gerar uma pseudo rota entre esses novos pontos, mas ao fazer o matching a versão utilizada não retorna as timestamps.

##### Objetivos: 
- Suprir a falta das timestamps nas coordenadas 
- Padronizar a saida para servir de entrada para outra aplicação. 

_Antes de tudo deve se atentar que existem duas definições de coordenadas, aquelas que ainda não foram alinhadas e aquelas que ja foram alinhadas (através do Map Matching do Graph Hopper). As coordenadas não alinhadas serão chamadas de coordenadas iniciais._

##### Etapas 

1. Nessa primeira etapa foi definido o algoritmo para suprir a falta de timestamps. A abordagem utilizada se basea num ponto inicial com timestamp e coordenada e a partir desse ponto definir a timestamp do proximo ponto, com esses dados aplicamos na seguinte formula:

h<sub>&theta;</sub>(x) = &theta;<sub>o</sub> x + &theta;<sub>1</sub>

2. Para calcular a distância entre duas coordenadas foi utilizado a [Euclidean Distance](https://en.wikipedia.org/wiki/Euclidean_distance) nas coordenadas alinhadas. Por um simples motivo, o graph hopper adiciona um pseudo ponto em cada curva formando um trajeto quase linear entre cada ponto.

3. É realizado um matching da primeira coordenada alinhada com as coordenadas iniciais (as coordenadas que possuem timestamps). 

4. 
 
5. Objetivo dessa implementação é suprir a falta das timestamps se baseando no matching das coordenadas antigas com as processadas utilizando distancia euclidiana entre os pontos para calcular as timestamps restantes.





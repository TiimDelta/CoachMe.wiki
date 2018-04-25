1. SQL injection ei ole võimalik, sest me kasutame back endis JPA Repositorit mis likvideerib antud turvariski.
2. Kasutajate tegemine ei ole meil praegusel hetkel veel võimalik ja seetõttu ei eksisteeri meil antud hetkel ka sellist turvariski.
3.  Me ei logi tegevuste andmeid veebilehel, seega ei ole võimalik pahatahtlikel isikutel saada logi, mis võiks konfidentsiaalset infot sisaldada.
    Javasrcipti injection ei tööta samuti, seega ei saa keegi toppida nt popup scripti meie saidile.
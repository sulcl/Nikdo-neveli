# Nikdo nevelí

Jak z malých pravidel vznikají velké vzory. Známé multiagentní
simulace z knihovny NetLogo, přeložené do hry pro děti i zvědavé
dospělé: nikdo jim nevelí, každý dělá jen malou věc — a dohromady
z toho vznikne něco velkého.

▶️ **Hrát: https://sulcl.github.io/Nikdo-neveli/**

> Hejno drží pohromadě, ačkoli ho nikdo neřídí. Světlušky se srovnají
> do společného blikání. Mravenci si vyšlapou cestičku, kterou nikdo
> nenakreslil. Vzor celku vzniká z pravidel jednotlivců.

## Stanice

1. **Hejno ptáků** — tři pravidla a žádný velitel (Boids)
2. **Světlušky** — blikání, které se samo srovná
3. **Mravenci a jídlo** — cestička, kterou nikdo nenakreslil
4. **Vlci a ovce** — houpačka predátorů a kořisti
5. **Lesní požár** — hustší les hoří dál, řídký oheň zastaví
6. **Dopravní zácpa** — zácpa z ničeho, bez nehody a semaforu
7. **Epidemie** — rýma, deštníky a ochrana pro ostatní
8. **Sousedé** — čtvrti, které nikdo nenaplánoval (Schelling)
9. **Hra života** — kamínky, které žijí podle pravidel o sousedech
10. **Termiti** — hromádky, které nikdo nestaví podle plánu

Každá stanice má dvě vrstvy nad touž simulací. Dětská (cca 6–7 let):
předpověď před spuštěním bez bodů a proher, jeden posuvník, ťukání
přímo do simulace, „aha“ vysvětlení, propojení s reálným světem
a předčítání na ťuknutí. Vrstva „pro zvědavé“ pro starší děti
a dospělé: další posuvníky, živý graf, přesné vysvětlení mechanismu,
jméno modelu a autora a odkaz na původní model.

Modely jsou zjednodušení, ne skutečnost — ukazují, jak by to mohlo
fungovat. Malá změna pravidel může výsledek úplně změnit a náhoda
hraje roli; i to je součást objevu.

Inspirace: [NetLogo Models Library](https://ccl.northwestern.edu/netlogo/models/)
(Center for Connected Learning, Northwestern University).

## Technicky

Svelte 5 + Vite + TypeScript, jedno offline HTML, instalovatelná PWA
s aktualizacemi. Simulační jádro je čistý TypeScript mimo Svelte
reaktivitu, vykreslování Canvas 2D. Česky, anglicky a německy.
Hraje se na mobilu, tabletu i počítači, po načtení funguje
i bez internetu.

Vytvořeno vibecodingem s Muse.

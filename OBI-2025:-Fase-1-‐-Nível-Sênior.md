## Cafeteria

A caneca do cliente tem capacidade de $C$ ml. Se Felipe preparar $k$ doses de café, os $C - kD$ ml 
restantes serão preenchidos com leite. Como o cliente deseja no mínimo $A$ e, no máximo, $B$ ml de leite,
a resposta do problema será `S` se $A\leq C - kD\leq B$. Falta determinar, porém, os valores que a 
variável $k$ pode assumir.

Isto pode ser feito de duas maneiras. A primeira delas é usar um laço de repetição (`for` ou `while`) que,
a cada iteração, atribuirá um valor para $k$. O valor inicial deve ser 1 e o máximo pode ser igual a
$C$ (porque Felipe tem que preparar ao menos uma dose de café e a caneca tem que comportar o café 
preparado). Para cada valor, se a condição $A\leq C - kD\leq B$ for verdadeira, o laço pode ser 
interrompido e a resposta será `S`. Se o laço se encerrar sem que a condição se torne verdadeira ao
menos uma vez, a resposta será `N`. Esta abordagem tem complexidade $O(C)$ (veja a solução em C).

A segunda forma de se abordar o problema é observar que, para que a quantidade de leite seja menor ou
igual a $B$, é preciso que $C - kD \leq B$. Manipulando esta desigualdade, obtemos

$$
k \geq \frac{C - B}{D}
$$

Assim, o primeiro valor de $k$ que satisfaz a desigualdade é o menor inteiro que é maior ou igual a 
$(C - B)/D$. Se este valor for tal que $A\leq C - kD$, a resposta será `S`, caso contrário será `N`
(pois o próximo valor válido seria o sucessor de $k$ e aumentar $k$ significar colocar mais café:
observe que a segunda condição falha quando não há leite suficiente). Esta solução tem
complexidade $O(1)$ (veja a solução em C++).

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int A, B, C, D;
    scanf("%d %d %d %d", &A, &B, &C, &D);

    for (int left = C - D; left >= 0; left -= D)
    {
        if (A <= left && left <= B)
        {
            printf("S\n");
            return 0;
        }
    }

    printf("N\n");

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int A, int B, int C, int D)
{
    int k = (C - B + D - 1)/D;

    return (C - k*D >= A) ? 'S' : 'N';
}

int main()
{
    int A, B, C, D;
    cin >> A >> B >> C >> D;

    cout << solve(A, B, C, D) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
A = int(input())
B = int(input())
C = int(input())
D = int(input())

k = (C - B + D - 1)//D

if C - k*D >= A:
    print('S')
else:
    print('N')
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int A = scanner.nextInt();
        int B = scanner.nextInt();
        int C = scanner.nextInt();
        int D = scanner.nextInt();

        for (int left = C - D; left >= 0; left -= D) {
            if (A <= left && left <= B) {
                System.out.println("S");
                System.exit(0);
            }
        }

        System.out.println("N");
    }
}
```
</details>

## Festa Junina

Embora o problema posicione a escola $E$, a lojinha $L$ e o supermercado $S$ em uma reta, para a solução
do problema é útil imaginar que os três estabelecimentos estejam posicionados no espaço bidimensional.

A primeira observação é que não é eficiente voltar a escola antes de ir ao próximo estabelecimento 
(por exemplo, usar a rota $E\to S\to E\to L\to E$). Assim, devemos avaliar apenas duas rotas:
$E\to S\to L\to E$ e $E\to L\to S\to E$. Em ambos casos as rotas correspondem às arestas de um triângulo
cujos vértices seriam $E, L$ e $S$, de modo que as distâncias percorridas seriam as mesmas.
Logo a resposta do problema seria a soma dos tamanhos destas arestas.

O tamanho de cada aresta seria a diferença entre o maior e o menor valor dentre as duas variáveis
envolvidas. Para evitar o uso de uma condicional (`if`, operador ternário, etc), podemos usar a função
`abs()` da biblioteca `stdlib.h`, a qual calcula a diferença, em valor absoluto, entre duas variáveis
$x$ e $y$ (isto é, $|x - y|$). Assim, a resposta $R$ do problema será dada por

$$
R = |E - L| + |L - S| + |S - E|
$$

Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int E, S, L;
    scanf("%d %d %d", &E, &S, &L);

    int ans = abs(E - S) + abs(S - L) + abs(L - E);

    printf("%d\n", ans);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int E, int S, int L)
{
    return abs(E - S) + abs(S - L) + abs(L - E);
}

int main()
{
    int E, S, L;
    cin >> E >> S >> L;

    cout << solve(E, S, L) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
E = int(input())
S = int(input())
L = int(input())

ans = abs(E - S) + abs(S - L) + abs(L - E)

print(ans)
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int E = scanner.nextInt();
        int S = scanner.nextInt();
        int L = scanner.nextInt();

        int ans = Math.abs(E - S) + Math.abs(S - L) + Math.abs(L - E);

        System.out.println(ans);
    }
}
```
</details>

## Fila

Assuma inicialmente que, exceto pelo aluno que ocupa a posição $N$, todos os $N - 1$ restantes poderiam colar.
Para retirar destes o que não poderão colar, por estarem na linha de visão do professor, podemos
proceder da seguinte maneira: seja $H_i$ a maior altura entre todos os estudantes que se sentaram,
em relação ao professor, à frente do estudante $i$. Então o estudante $i$ não poderá colar se 
$i > H_i$. 

Fazendo $H_N = a_N$, os valores de $H_i$ podem ser computados a por meio de uma recorrência: 
$H_i = \max(H_{i + 1}, a_{i + 1})$, ou seja, $H_i$ é igual a $H_{i + 1}$, se o aluno $i + 1$ tem altura
menor ou igual a $H_{i + 1}$ (que é a maior altura possível entre os colegas que estão à frente dele),
ou será igual à altura do estudante $i + 1$.

Assim, partindo do estudante $N$ e atualizando os valores de $H_i$ a cada iteração, o problema pode
ser resolvido em $O(N)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

#define MAX 100010

int xs[MAX];

int main()
{
    int N;
    scanf("%d", &N);

    for (int i = 0; i < N; ++i)
        scanf("%d", xs + i);

    int ans = N - 1, max = xs[N - 1];

    for (int i = N - 2; i >= 0; --i)
    {
        if (xs[i] > max)
        {
            --ans;
            max = xs[i];
        }
    }

    printf("%d\n", ans);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int N, vector<int>& xs)
{
    reverse(xs.begin(), xs.end());

    auto ans = N, h = 0;

    for (auto x : xs)
    {
        ans -= x > h ? 1 : 0;
        h = max(h, x);
    }

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    int N;
    cin >> N;

    vector<int> xs(N);

    for (auto& x : xs)
        cin >> x;

    cout << solve(N, xs) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```python
N = int(input())
hs = list(map(int, input().split()))[::-1]

ans = N
best = 0

for h in hs:
    if h > best:
        ans -= 1
        best = h

print(ans)
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.io.InputStreamReader;
import java.io.BufferedReader;
import java.util.Arrays;

public class solution {
    public static void main(String[] args) {
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));

        int N = 0;
        int[] xs = null;

        try {
            String line = reader.readLine();
            N = Integer.parseInt(line);

            line = reader.readLine();
            xs = Arrays.stream(line.split(" "))
                             .mapToInt(Integer::parseInt)
                             .toArray();
        } catch (Exception ex) {
        }

        int ans = N - 1, h = xs[N - 1];

        for (int i = N - 2; i >= 0; --i) {
            if (xs[i] > h) {
                h = xs[i];
                ans -= 1;
            }
        }

        System.out.println(ans);
    }
}
```
</details>

## Gráfico de Barras

Há duas abordagens possíveis para a solução deste problema. A primeira delas é desenhar o gráfico de
barras do topo à base, uma linha por vez, isto é, da linha $H$ até a linha $1$, onde 
$H = \max\lbrace X_1, X_2, \ldots, X_N\rbrace$.
Fixada uma linha $i$, o elemento $a_{ij}$ da $j$-ésima coluna será igual a $1$ se $X_j \geq i$, ou zero,
caso contrário. Esta solução tem complexidade $O(HN)$ e dispensa a criação explícita da matriz (veja 
a solução em C).

Na segunda abordagem a matriz é construída explicitamente. Alocada a matriz $A_{H\times N}$, é possível
preencher uma coluna por vez, da base ao topo, colocando $X_i$ dígitos $1$, de baixo para cima, na coluna
$i$. Após o preenchimento a matriz deve ser impressa, do topo à base. Esta solução também tem
complexidade $O(NH)$ (veja a solução em C++).

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int N;
    scanf("%d", &N);

    int hs[N];

    for (int i = 0; i < N; ++i)
        scanf("%d", hs + i);

    int H = 0;

    for (int i = 0; i < N; ++i)
        if (hs[i] > H)
            H = hs[i];

    for (int h = H; h >= 1; --h)
        for (int i = 0; i < N; ++i)
            printf("%d%c", hs[i] >= h ? 1 : 0, i == N - 1 ? '\n' : ' ');

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int N, int H, const vector<int>& hs)
{
    vector<vector<int>> ans(H, vector<int>(N, 0));

    for (int i = 0; i < N; ++i)
        for (int h = 0; h < hs[i]; ++h)
            ans[h][i] = 1;

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int N;
    cin >> N;

    vector<int> hs(N);

    for (auto& h : hs)
        cin >> h;

    auto H = *max_element(hs.begin(), hs.end());
    auto ans = solve(N, H, hs);

    for (int h = H - 1; h >= 0; --h)
        for (int i = 0; i < N; ++i)
            cout << ans[h][i] << (i + 1 == N ? '\n' : ' ');

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
N = int(input())
hs = list(map(int, input().split()))

H = max(hs)

for h in range(H, 0, -1):
    line = list(map(lambda x: str(int(x >= h)), hs))
    print(' '.join(line))
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;
import java.util.Arrays;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int N = scanner.nextInt();
        int[] hs = new int[N];

        for (int i = 0; i < N; ++i)
            hs[i] = scanner.nextInt();

        int H = Arrays.stream(hs).max().getAsInt();

        for (int h = H; h >= 1; --h) {
            for (int i = 0; i < N; ++i)
            {
                if (i > 0) {
                    System.out.print(' ');
                }

                if (hs[i] >= h) {
                    System.out.print('1');
                } else {
                    System.out.print('0');
                }
            }

            System.out.println();
        }
    }
}
```
</details>


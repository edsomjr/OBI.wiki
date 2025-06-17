## Colchão

Mantida fixa a orientação da porta, o problema consiste em determinar se alguma das três faces do colchão ($AB, AC$ ou $BC$), rotacionadas ou
não, pode passar pela porta. O predicado `fit()` abaixo retorna verdadeiro se a face $xy$ (ou sua rotação $yx$) passa pela porta $LH$:
```cpp
bool fit(int x, int y, int L, int H)
{
    return (x <= L and y <= H) or (y <= L and x <= H);
}
```

Implementado este predicado, a solução consiste em verificar as três faces do colchão. Esta solução tem complexidade $O(1)$. É possível 
implementar as verificações diretamente no código, sem necessidade de uma função auxiliar, pois são apenas 6 testes.

É possível reduzir o número de testes ordenando as dimensões $A, B, C$ do colchão e as dimensões $H, L$ da porta. Assumindo que $A\leq B\leq C$
e $L\leq H$, basta um único teste: $A \leq L\ \land\ B\leq H$. Esta variante foi implementada na solução em Python apresentada abaixo.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int A, B, C, H, L;
    scanf("%d %d %d %d %d", &A, &B, &C, &H, &L);

    if ((A <= H && B <= L) || (B <= H && A <= L) ||
        (A <= H && C <= L) || (C <= H && A <= L) ||
        (B <= H && C <= L) || (C <= H && B <= L))
    {
        printf("S\n");
    } else
    {
        printf("N\n");
    }

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

bool fit(int A, int B, int H, int L)
{
    return (A <= H and B <= L) or (B <= H and A <= L);
}

int main()
{
    int A, B, C, H, L;
    cin >> A >> B >> C >> H >> L;

    auto ans = fit(A, B, H, L) or fit(A, C, H, L) or fit(B, C, H, L); 

    cout << (ans ? 'S' : 'N') << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
A, B, _ = sorted(map(int, input().split()))
H, L = sorted(map(int, input().split()))

if A <= H and B <= L:
    print("S")
else:
    print("N")
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main {

    public static boolean fit(int A, int B, int H, int L) {
        return (A <= H && B <= L) || (B <= H && A <= L);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int A = scanner.nextInt();
        int B = scanner.nextInt();
        int C = scanner.nextInt();
        int H = scanner.nextInt();
        int L = scanner.nextInt();

        boolean ans = fit(A, B, H, L) || fit(A, C, H, L) || fit(B, C, H, L); 

        if (ans)
            System.out.println("S");
        else
            System.out.println("N");
    }
}
```
</details>

## O Tabuleiro Esburacado

Este é um problema cuja solução demanda a simulação do passeio do cavalo. O cavalo está posicionado inicialmente no ponto $(4, 3)$ e deve ser
movimentando até $N$ vezes, parando a simulação caso ele caia em um buraco ou caso consiga se mover exatamente $N$ vezes. Cada um dos 8 
movimentos possíveis atualizam as coordenadas $x$ e $y$ de sua posição atual, de acordo com o seu identificador:

- `1`: $+1$ na coordenada $x$, $+2$ na coordenada $y$;
- `2`: $+2$ na coordenada $x$, $+1$ na coordenada $y$;
- `3`: $+2$ na coordenada $x$, $-1$ na coordenada $y$;
- `4`: $+1$ na coordenada $x$, $-2$ na coordenada $y$;
- `5`: $-1$ na coordenada $x$, $-2$ na coordenada $y$;
- `6`: $-2$ na coordenada $x$, $-1$ na coordenada $y$;
- `7`: $-2$ na coordenada $x$, $+1$ na coordenada $y$;
- `8`: $-1$ na coordenada $x$, $+2$ na coordenada $y$.

Após cada movimento, deve ser verificado se a nova posição coincide ou não com um dos quatro buracos.

A solução tem complexidade $O(N)$. Em linguagens que possuem, em sua biblioteca padrão, estruturas como pares, vetores, dicionários e conjuntos, a implementação pode ser reduzida; nas demais, uma cadeia de condicionais é suficiente. 

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int N;
    scanf("%d", &N);

    int x = 4, y = 3, ans = 0;

    while (N--)
    {
        int M;
        scanf("%d", &M);

        ++ans;

        if (M == 1)
        {
            x += 1;
            y += 2;
        } else if (M == 2)
        {
            x += 2;
            y += 1;
        } else if (M == 3)
        {
            x += 2;
            y -= 1;
        } else if (M == 4)
        {
            x += 1;
            y -= 2;
        } else if (M == 5)
        {
            x -= 1;
            y -= 2;
        } else if (M == 6)
        {
            x -= 2;
            y -= 1;
        } else if (M == 7)
        {
            x -= 2;
            y += 1;
        } else
        {
            x -= 1;
            y += 2;
        }

        if ((x == 1 && y == 3) || (x == 2 && y == 3) || (x == 2 && y == 5) || (x == 5 && y == 4))
            break;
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
using ii = pair<int, int>;

const vector<ii> moves { { 1, 2 }, { 2, 1 }, { 2, -1 }, { 1, -2 }, { -1, -2 }, { -2, -1 }, { -2, 1 }, { -1, 2 } };
set<ii> holes { { 1, 3 }, { 2, 3 }, { 2, 5 }, { 5, 4 } };

auto solve(const vector<int>& ms)
{
    ii pos { 4, 3 };
    auto ans = 0;

    for (auto m : ms)
    {
        auto [dx, dy] = moves[--m];
        auto& [x, y] = pos;

        x += dx;
        y += dy;
        ++ans;

        if (holes.count(pos))
            break;
    }

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    int N;
    cin >> N;

    vector<int> ms(N);

    for (auto& m : ms)
        cin >> m;

    cout << solve(ms) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
def solve(ms):
    moves = [(1, 2), (2, 1), (2, -1), (1, -2), (-1, -2), (-2, -1), (-2, 1), (-1, 2)]
    holes = set([(1, 3), (2, 3), (2, 5), (5, 4)])
    pos = (4, 3)
    ans = 0

    for m in ms:
        dx, dy = moves[m - 1]
        x, y = pos
        pos = (x + dx, y + dy)
        ans += 1

        if pos in holes:
            break

    return ans


if __name__ == '__main__':
    N = int(input())
    ms = map(int, input().split())
    print(solve(ms))
```
</details>

## Frequência na aula

Há diferentes abordagens possíveis para este problema. A primeira delas é inicializar um contador com o valor zero e, para cada valor
$x\in [0,V]$, onde $V = \max\lbrace V_1, V_2, \ldots, V_N\rbrace$, confrontar cada um dos $N$ elementos da sequência  com $x$: caso exista um
índice $j$ tal que $x = V_j$, incremente o contador em uma unidade. Ao final do processo este contador será a resposta do problema.

Esta abordagem tem complexidade $O(NV)$ e, embora receba o veredito TLE, é suficiente para obter os 40 pontos que o caderno atribui a um 
conjuntos de testes onde $N, V\leq 10^3$ pois, com estas restrições, vale que $NV\leq 10^6$ (atualmente, no contexto de problemas de competição,
para evitar o TLE, o número aproximado do total de operações do algoritmo deve estar próximo de, no máximo, $10^8$).

Para linguagens que possuam, em sua biblioteca padrão, a implementação da estrutura de dados `set`, que abstrai o conceito matemático de
conjuntos, há uma abordagem bastante direta. Basta criar um `set` $s$ e inserir cada um dos elementos $V_i$ dados na entrada em $s$. 
A resposta do problema será dada pelo tamanho de $s$ (as soluções em C++ e Python implementam esta abordagem).

Esta segunda abordagem tem complexidade ou $O(N)$ ou $O(N\log N)$, dependendo do custo de inserção de um elemento no conjunto (que, por sua vez,
depende da implementação do `set` na linguagem, que pode ser feita por tabelas _hash_ ou por árvores auto-balanceadas).

Em linguagem que não contam com `set` em sua API padrão, é possível resolver o problema por meio uma variação da técnica de histograma. 
Crie um vetor $h$ com capacidade para armazenar, pelo menos, $10^6 + 1$ elementos (pois $10^6$ é o maior valor possível para um elemento $V_i$, segundo o texto do problema, e o termo $+1$ se deve ao fato de que vetores em $C$ são indexados a partir de 0), todos tendo zero como valor inicial. 
Para cada elemento $V_i$ dado
na entrada, faça $h[V_i] = 1$, sinalizando que ao menos um elemento da sequência tem valor igual a $V_i$. Deste modo, o vetor $h$ indica se um dado
valor estava ou não presente na entrada. A resposta $R$ do problema é dada então por

$$
R = \sum_{i=0}^{10^6}  h[i]
$$

Esta abordagem tem complexidade $O(V + N)$, onde o termo $V$ provém da criação e inicialização do vetor $h$. A solução em C apresentada abaixo
implementa esta abordagem.

Por fim, é possível resolver este problema ordenando a sequência $V_1, V_2, \ldots, V_N$ dada na entrada, obtendo uma sequência $U_1, U_2, \ldots,
U_N$ (é indiferente se ordenação é não-crescente ou não-decrescente). Após criar um contador $S$, com valor inicial igual a $1$, basta olhar
todos os elementos, a partir de $U_2$, comparando-os com os seus antecessores na sequência: se $U_{i} \neq U_{i - 1}$, então $U_i$ é um novo elemento,
não contabilizado ainda, de modo que $S$ deve ser incrementando em uma unidade. Após avaliar todos os elementos da sequência $U$, a resposta do 
problema será $S$.

Esta última abordagem tem complexidade $O(N\log N)$, por conta da ordenação. Ela foi implementada na solução em Java apresentada abaixo.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int hist[1000001];

int main()
{
    int N;
    scanf("%d", &N);

    while (N--)
    {
        int x;
        scanf("%d", &x);

        hist[x] = 1;
    }

    int ans = 0;

    for (int i = 0; i <= 1000000; ++i)
        ans += hist[i];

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

int main()
{
    ios::sync_with_stdio(false);

    int N;
    cin >> N;

    set<int> s;

    while (N--)
    {
        int x;
        cin >> x;

        s.emplace(x);
    }

    cout << s.size() << '\n';

    return 0;
},
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
N = int(input())

s = set()

for _ in range(N):
    s.add(int(input()))

print(len(s))
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int N = scanner.nextInt();

        int[] xs = new int[N];

        for (int i = 0; i < N; ++i) {
            xs[i] = scanner.nextInt();
        }

        Arrays.sort(xs);

        int ans = 1;

        for (int i = 1; i < N; ++i) {
            if (xs[i] != xs[i - 1]) {
                ans += 1;
            }
        }

        System.out.println(ans);
    }
}
```
</details>

## Tarzan

Seja $G$ um grafo cujos vértices são as árvores. Há uma aresta entre as árvores $a, b\in V$ se a distância euclidiana entre elas é menor ou
igual a $D$, isto é, $(a, b)\in E$ se, e somente se,

$$
d(a, b) = \sqrt{(a_x - b_x)^2 + (a_y - bỳ)^2} \leq D
$$

Para evitar o uso de aritmética de ponto flutuante, e seus potenciais problemas de precisão, a condição anterior pode ser substituída pela 
condição

$$
d^2(a, b) = (a_x - b_x)^2 + (a_y - bỳ)^2 \leq D^2
$$

Esta segunda condição é equivalente à primeira e pode ser avaliada usando apenas aritmética de números inteiros. A solução do problema consiste
em determinar se $G$ é um grafo conectado ou não. Isso pode ser feito de três maneiras:

1. iniciar uma travessia em profundidade em uma árvore qualquer. Se, ao final da travessia, todas as $N$ árvore forem visitadas, a resposta será '`S`' (ver solução em C);
2. usar a mesma estratégia, substituindo a travessia em profundidade por uma travessia em largura (ver solução em Python);
3. iniciar uma estrutura _union-find_ e, a cada árvore lida na entrada, fazer as uniões com todas as árvores previamente lidas que estejam a 
$D$ unidades ou menos de distância. Se, ao final do processamento da entrada, houver um único componente conectado, a resposta será '`S`' (ver
a solução em C++).

Todas as três soluções possíveis tem complexidade $O(N^2)$, devido ao custo de construção do grafo G.


<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

#define MAX 1010

int adj[MAX][MAX];
int visited[MAX];
int ps[MAX][2];

void dfs(int u)
{
    if (visited[u])
        return;

    visited[u] = 1;

    for (int i = 1; i <= adj[u][0]; ++i)
        dfs(adj[u][i]);
}

char solve(int N)
{
    dfs(0);

    int count = 0;

    for (int u = 0; u < N; ++u)
        count += visited[u];

    return count == N ? 'S' : 'N';
}

int main()
{
    int N, D;
    scanf("%d %d", &N, &D);

    for (int i = 0; i < N; ++i)
    {
        scanf("%d %d", &ps[i][0], &ps[i][1]);

        for (int j = 0; j < i; ++j)
        {
            if ((ps[i][0] - ps[j][0])*(ps[i][0] - ps[j][0]) + (ps[i][1] - ps[j][1])*(ps[i][1] - ps[j][1]) <= D*D)
            {
                adj[i][0]++;
                adj[i][adj[i][0]] = j;

                adj[j][0]++;
                adj[j][adj[j][0]] = i;
            }
        }
    }

    printf("%c\n", solve(N));

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;
using ii = pair<int, int>;

class UnionFind
{
    vector<int> parent, size;
    int count;

public:
    UnionFind(int N) : parent(N + 1), size(N + 1, 1), count(N)
    {
        iota(parent.begin(), parent.end(), 0);
    }

    bool same_set(int i, int j)
    {
        return find_set(i) == find_set(j);        
    }

    void union_set(int i, int j)
    {
        if (same_set(i, j))
            return;

        int p = find_set(i);
        int q = find_set(j);

        if (size[p] < size[q])
            swap(p, q);

        parent[q] = p;
        size[p] += size[q];
        --count;
    }

    int find_set(int i)
    {
        return parent[i] == i ? i : (parent[i] = find_set(parent[i]));
    }

    int components() const
    {
        return count;
    }
};

auto solve(int N, int D, const vector<ii>& ps)
{
    UnionFind ufds(N);

    for (int u = 0; u < N; ++u)
    {
        auto [ux, uy] = ps[u];

        for (int v = u + 1; v < N; ++v)
        {
            auto [vx, vy] = ps[v];
        
            if ((ux - vx)*(ux - vx) + (uy - vy)*(uy - vy) <= D*D)
                ufds.union_set(u, v);
        }
    }

    return ufds.components() == 1 ? 'S' : 'N';
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);

    int N, D;
    cin >> N >> D;

    vector<ii> ps(N);

    for (auto& [x, y] : ps)
        cin >> x >> y;

    cout << solve(N, D, ps) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
import queue

def solve(N, adj):
    oo = 10 ** 9 + 7
    dist = [oo] * N

    q = queue.Queue()
    q.put(0)
    dist[0] = 0

    while not q.empty():
        u = q.get()

        for v in adj[u]:
            if dist[v] == oo:
                dist[v] = dist[u] + 1
                q.put(v)

    if sum([1 for x in dist if x < oo]) == N:
        return 'S'
    else:
        return 'N'


if __name__ == '__main__':
    N, D = map(int, input().split())

    ps = []

    for _ in range(N):
        x, y = map(int, input().split())
        ps.append((x, y))

    adj = {}

    for i in range(N):
        adj[i] = []

    for i in range(N):
        for j in range(i + 1, N):
            x, y = ps[i]
            u, v = ps[j]

            if (x - u)**2 + (y - v)**2 <= D**2:
                adj[i].append(j)
                adj[j].append(i)

    print(solve(N, adj))
```
</details>

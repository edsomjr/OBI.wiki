## Campeonato

Para determinar o vencedor do campeonato, primeiramente é preciso determinar o número de pontos que cada clube obteve no campeonato. Segundo
o texto do problema, temos $C_p = 3\times C_v + C_e$ e $F_p = 3\times F_v + F_e$. Agora, há apenas 3 cenários possíveis:

1. se o Cormengo obteve mais pontos ou, caso ambos clubes tenham mesmo número de pontos, mas ele obteve maior saldo de gols, Cormengo será o campeão e a saída será igual a '`C`'. Em notação matemática, $C_p > F_p$ ou $C_p = F_p$ e $C_s > F_s$;
2. de forma análoga, Flaminthians será campeão se $F_P > C_p$ ou $F_p = C_p$ e $F_s > F_e$ e a saída será '`F`'; ou
3. o campeonato termina empatado, com saída igual a '`=`'.

Os três cenários podem ser determinados por uma sequência de `if-else`. Em C++ é possível fazer as comparações simultaneamente, se forem
utilizados pares para representar os pontos e o saldo de gols de cada time.

Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int Cv, Ce, Cs, Fv, Fe, Fs;
    scanf("%d %d %d %d %d %d", &Cv, &Ce, &Cs, &Fv, &Fe, &Fs);

    int C = 3*Cv + Ce, F = 3*Fv + Fe;

    if (C > F || (C == F && Cs > Fs))
        printf("C\n");
    else if (F > C || (C == F && Fs > Cs))
        printf("F\n");
    else
        printf("=\n");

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

int main()
{
    ios::sync_with_stdio(false);

    int Cv, Ce, Cs, Fv, Fe, Fs;
    cin >> Cv >> Ce >> Cs >> Fv >> Fe >> Fs;

    ii C(3*Cv + Ce, Cs), F(3*Fv + Fe, Fs);

    cout << (C > F ? 'C' : (F > C ? 'F' : '=')) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
Cv, Ce, Cs, Fv, Fe, Fs = map(int, input().split())

C = 3*Cv + Ce
F = 3*Fv + Fe

if C > F or (C == F and Cs > Fs):
    print("C")
elif F > C or (C == F and Fs > Cs):
    print("F");
else:
    print("=")
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int Cv = scanner.nextInt();
        int Ce = scanner.nextInt();
        int Cs = scanner.nextInt();

        int Fv = scanner.nextInt();
        int Fe = scanner.nextInt();
        int Fs = scanner.nextInt();

        int C = 3*Cv + Ce;
        int F = 3*Fv + Fe;

        if (C > F || (C == F && Cs > Fs))
            System.out.println("C");
        else if (F > C || (C == F && Fs > Cs))
            System.out.println("F");
        else
            System.out.println("=");
    }
}
```
</details>

## Busca na Internet

O problema consiste em determinar quantas pessoas clicaram no primeiro link. O inteiro $t$, dado na entrada, corresponde ao número de pessoas
que clicaram no link no terceiro dia. Segundo o texto do problema, este número é igual a metade das pessoas $s$ que clicaram no segundo dia,
isto é,

$$
t = \frac{s}{2},
$$

de modo que $s = 2t$. O número de pessoas que clicaram no segundo dia é a igual a metade do número de pessoas $p$ que clicaram no primeiro dia.
De forma análoga, temos

$$
s = \frac{p}{2}
$$

e

$$
p = 2s = 2(2t) = 4t
$$

Portanto a resposta do problema é dada por $4t$. Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int t;
    scanf("%d", &t);

    printf("%d\n", t << 2);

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
    int t;
    cin >> t;

    cout << 4*t << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
t = int(input())
print(4*t)
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int t = scanner.nextInt();

        System.out.println(4*t);
    }
}
```
</details>

## Desafio do maior número

Problema consiste em determinar o maior dentre os números apresentados na entrada. Uma solução direita consiste em inicializar uma variável
$r$ com o valor zero (pois os demais número válidos da entrada são todos maiores ou iguais a 1) e, a cada número lido $x$, verificar se
este número é maior do que o valor atual de $r$: em caso afirmativo, atribuir a $r$ o valor de $x$. Tal solução tem complexidade $O(N)$,
onde $N$ é a quantidade de números dados na entrada.

Há uma segunda solução, com uso de memória maior ($O(N)$, contra a memória $O(1)$ da solução anterior), porém com código potencialmente mais 
curto. Ela consiste em ler todos os inteiros
da entrada de uma só vez e utilizar uma função da API padrão da linguagem para extrair o máximo (em C++, a função `max_element()`, ou a 
função `max()` de Python). A complexidade de tempo de execução permanece $O(N)$ (no caso de Python, bastam duas linhas para a solução.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int x, ans = 0;

    while (scanf("%d", &x), x)
        if (x > ans)
            ans = x;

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
    cin.tie(NULL);

    vector<int> xs;
    int x;

    while (cin >> x, x)
        xs.emplace_back(x);

    cout << *max_element(xs.begin(), xs.end()) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
xs = map(int, input().split())
print(max(xs))
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int ans = 0;

        while (scanner.hasNext())
        {
            int x = scanner.nextInt();

            if (x == 0)
                break;

            ans = Math.max(ans, x);
        }

        System.out.println(ans);
    }
}
```
</details>

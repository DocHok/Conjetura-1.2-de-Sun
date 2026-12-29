# Quando as congruências primas não passam às truncaturas compostas

**Cláudio Ferreira · 28 de dezembro de 2026 · Nota de investigação com assistência de IA**

A segunda construção preserva a soma de Ramanujan e falha em pelo menos um de dois índices para cada primo maior que 3. A primeira estabelece um fenómeno diferente. Para cada limite real prescrito, construímos uma série com coeficientes inteiros não nulos que satisfaz as congruências primas, mas falha em todos os dobros de primos ímpares. Classificamos os multiplicadores cuja falha é independente do limite. O ponto de partida é a [construção do LuminaBench](https://github.com/LuminaBench/solved-conjectures/blob/67c273b85056f77609232f1ee5d73dfd6ab084b6/solves/nonzero-prime-truncation-lift/paper.tex) relativa à [conjetura 1.2 de Zhi-Wei Sun](https://doi.org/10.3934/era.2020070).

## 1. Construção e teorema

Fixe-se $x\in\mathbb R$. Ponha-se $S_0=S_2=0$, $S_1=1$ e, para $n\ge3$,

$$
h_n=\frac{2n^2(n+1)}{2^n},\qquad z_n=\left\lfloor x/h_n\right\rfloor,\qquad
S_n=h_nz_n+\frac{2n(n+1)(1+n^4)}{2^n}.
$$

Definam-se $a_k=2^k(S_{k+1}-S_k)/(k+1)$ e $\tilde a_k=a_k$ salvo em dois índices, onde $\tilde a_8=a_8+5$ e $\tilde a_9=a_9-9$. Para qualquer das sequências de somas parciais $T=S,\tilde S$, escreva-se

$$
\tilde S_n=\sum_{k=0}^{n-1}\frac{(k+1)\tilde a_k}{2^k},
\qquad Q_{p,r}(T)=\frac{T_{pr}-pT_r}{(pr)^2}.
$$

Usamos $v_p(p)=1$ e $v_p(0)=+\infty$. Há falha quando $v_p(Q_{p,r})<0$. Dizemos que é universal se ocorre para todo $x$, fixados $p,r$.

**Teorema.** Para cada primo ímpar $p$ valem as seguintes afirmações.

1. $\tilde S_n\to x$.
2. $\tilde a_k\sim-k^5$.
3. $|\tilde a_k|^{1/k}\to1$.
4. $\tilde a_k\in\mathbb Z\setminus\{0\}$ para todo $k\ge0$.
5. $\tilde S_p\equiv p\pmod{p^2}$.
6. $v_p(Q_{p,2}(\tilde S))=-1$.
7. Há infinitos $r\ge3$ com $v_p(Q_{p,r}(\tilde S))=-1$, incluindo todos os $r\equiv-1\pmod p$.

**Classificação exata.** Para a construção inicial, o conjunto dos multiplicadores positivos com falha universal é

$$
U_p(S)=\{2\}\cup\{r\ge3:r\equiv-1\pmod p\}.
$$

Para a sequência modificada, $U_p(\tilde S)=U_p(S)$ se $p>3$, enquanto $U_3(\tilde S)=U_3(S)\cup\{3,9\}$.

## 2. Limite, crescimento e coeficientes

Por telescopagem, $S_n$ é a soma parcial com coeficientes $a_k$. As duas alterações acrescentam $45/256$ e $-45/256$ às parcelas de índices 8 e 9. Assim,

$$
\tilde S_n=S_n+\frac{45}{256}\mathbf1_{\{n=9\}}.
$$

Como $0\le x-h_nz_n<h_n$ e os dois termos de erro tendem a zero, ambas as séries somam $x$.

Os primeiros coeficientes são $1,-1,328+12z_3$. Para $k\ge3$, por expansão,

$$
a_k=(k+1)(k+2)z_{k+1}-2k^2z_k+B_k,\qquad
B_k=2-k+(k+1)^4(k+2)-2k^5.
$$

Todos são inteiros. Substituindo cada piso pelo argumento menos a parte fracionária, os termos em $x$ cancelam-se e

$$
-(k+1)(k+2)<a_k-B_k<2k^2.
$$

Daí $a_k=-k^5+O(k^4)$ e o limite da raiz. Para $k=3,\ldots,7$, os limites inferiores estritos são, pela ordem, $773,1670,2777,3596,3173$. O terceiro coeficiente é congruente a 4 módulo 12. Em $k=8$, $\tilde a_8=73+90z_9-128z_8$ é ímpar. Para $k\ge9$,

$$
\tilde a_k\le a_k<-P(k),\qquad P(k)=k^5-6k^4-14k^3-18k^2-8k-4.
$$

Temos $P(9)=7943$ e $P(k)/k^4$ é estritamente crescente para $k>0$. Isto prova I–IV.

## 3. Congruências e classificação

Para $n\ge3$ escreva-se $2^{n-1}S_n=n(1+nD_n)$, onde

$$
D_n=1+(n+1)(z_n+n^3).
$$

Em particular $2^{p-1}S_p\equiv p\pmod{p^2}$. Como $p2^{p-1}\equiv p\pmod{p^2}$ pelo pequeno teorema de Fermat, segue V. Assim $r=1$ passa sempre. Para $n=2p$, o fator $1+2pD_{2p}$ é uma unidade em $p$. Como $S_2=0$, segue VI. Nenhum destes índices é 9.

### Uma só congruência para todos os $r\ge3$

Ponha-se $e=v_p(r)$ e $u=2^{r(p-1)}$. Pelo pequeno teorema de Fermat e pela expansão binomial aplicada $e$ vezes à potência de expoente $p$, temos $u\equiv1\pmod{p^{e+1}}$. Logo

$$
2^{r-1}(S_{pr}-pS_r)
=pr\,[u^{-1}(1+prD_{pr})-(1+rD_r)]
\equiv-pr^2D_r\pmod{p^{2e+2}}.
$$

Com efeito, os termos descartados dentro dos parênteses são divisíveis por $p^{e+1}$ e $v_p(pr)=e+1$. Dividindo por $(pr)^2$ obtemos

$$
2^{r-1}Q_{p,r}(S)\equiv-D_r/p\pmod{\mathbb Z_p}.
$$

Se $r\equiv-1\pmod p$, então $D_r\equiv1\pmod p$ e a valoração é $-1$. Caso contrário, existe uma única classe de $z_r$ módulo $p$ que anula $D_r$, pois $r+1$ é invertível. Qualquer inteiro $z$ dessa classe é realizável com $x\in[zh_r,(z+1)h_r)$. Isto inclui $p\mid r$ e prova as duas direções da classificação para $S$.

### O que muda no índice 9

Escreva-se $d=45/256$. A correção do quociente é

$$
Q_{p,r}(\tilde S)-Q_{p,r}(S)
=\frac{d}{(pr)^2}\left(\mathbf1_{\{pr=9\}}-p\mathbf1_{\{r=9\}}\right).
$$

- Para $(p,r)=(3,3)$, a correção $d/81$ tem valoração $-2$.
- Para $(p,r)=(3,9)$, a correção $-3d/729$ tem valoração $-3$.

O quociente original tem valoração pelo menos $-1$. Logo não há cancelamento nos dois casos, que passam a falhar universalmente.

Para $r=9$ e $p>3$, a correção é $-d/(81p)$. Se $p=5$, esta é integral em $p$, preservando a falha com valoração $-1$. Se $p>5$, a condição de integralidade passa a ser $D_9+2^8d/81\equiv0\pmod p$. O coeficiente de $z_9$ continua a ser 10, invertível. Há portanto uma classe que passa. Nos restantes casos a correção é nula. Ficam provadas VII e a classificação completa.

## 4. Alcance em relação a Sun

Na [versão 10 do artigo, p. 12](https://arxiv.org/pdf/1911.05456#page=12), a conjetura 1.2 requer a congruência (1.100) nos primos admissíveis e conclui que $(U_{pn}-p\delta U_n)/(pn)^2\in\mathbb Z_p$ para todo $n\ge1$, onde $U$ designa a soma parcial e os três símbolos de Legendre coincidem em $\delta$. A versão arXiv v10 exige $bm\ne0$ e não exclui a família binomial.

Na [edição da Electronic Research Archive, p. 1284](https://www.aimspress.com/aimspress-data/era/2020/3/PDF/1935-9179_2020_3_1273.pdf#page=12), a conjetura exige $bcm\ne0$ e exclui a existência de inteiros $A,x$ tais que, para todo $n\ge0$,

$
a_n=A\binom{2n}{n}\sum_{k=0}^{n}\binom{2k}{k}^2\binom{2(n-k)}{n-k}x^{n-k}.
$

O [source.json](https://github.com/LuminaBench/solved-conjectures/blob/67c273b85056f77609232f1ee5d73dfd6ab084b6/solves/nonzero-prime-truncation-lift/source.json) e o [Spec.lean](https://github.com/LuminaBench/solved-conjectures/blob/67c273b85056f77609232f1ee5d73dfd6ab084b6/solves/nonzero-prime-truncation-lift/Spec.lean) seguem a revista nestes dois pontos. Adotamos a versão publicada. As duas construções tomam $c=1$ e satisfazem a exclusão, pelo que também dão contraexemplos à formulação do arXiv.

Na [formulação Lean de referência](https://github.com/LuminaBench/solved-conjectures/blob/67c273b85056f77609232f1ee5d73dfd6ab084b6/solves/nonzero-prime-truncation-lift/Proof.lean#L184), tomam-se $b=c=1$, $m=2$, $d_1=d_2=d_3=1$ e $(c_1,c_2,c_3)=(1,0,0)$. A condição inicial segue de $\tilde a_0=1$. A família binomial excluída pela revista tem coeficiente de índice 1 par, enquanto $\tilde a_1=-1$.

Para garantir a hipótese algébrica escolha-se $x=\alpha/\pi$ com $\alpha$ real algébrico, inclusive $\alpha\ne0$. O limite da raiz é $1<2$. O caso $r=2$ viola a conclusão para cada primo $p>3$. A classificação também se mantém se restringirmos os limites a estes valores não nulos, pois cada intervalo de comprimento positivo contém algum racional não nulo dividido por $\pi$.

A classificação refere-se a estas duas construções. Nada se conclui sobre outras classes de séries com restrições adicionais.

## 5. Limites da primeira construção

**Valores possíveis do coeficiente de índice 8.** Escreva-se $x/h_8=m+t$, com $m$ inteiro e $0\le t<1$. Como $h_8/h_9=64/45$, se $b$ é o resto de $64m$ módulo 45, então

$$
\frac{\tilde a_8-73}{2}=-b+45\left\lfloor\frac{b+64t}{45}\right\rfloor.
$$

O lado direito é inteiro, maior que $-45$ e menor que 64. Todos os valores de $-44$ a 0 ocorrem com $t=0$, pois $b$ percorre todos os restos. Para obter um inteiro $j$ de 1 a 63, escolha-se $b\equiv-j\pmod{45}$ e $t=j/64$. Logo a faixa exata contém **todos os ímpares de −15 a 199**.

**D-finitude.** Para $F(t)=\sum_{k\ge0}\tilde a_k t^k$, o raio é 1. Pelo teorema de Pólya–Carlson, uma série de coeficientes inteiros com este raio é racional ou tem o círculo unitário como fronteira natural. Uma série D-finita satisfaz uma equação diferencial linear polinomial, pelo que só pode ter um número finito de singularidades no plano finito. Teria, portanto, de ser racional sobre $\mathbb Q$ (ver também [Bell et al.](https://arxiv.org/abs/2306.02590)). Nesse caso $F(1/2)+F'(1/2)/2=x$ seria racional, impossível para $x=\alpha/\pi$ com $\alpha$ algébrico real não nulo. Se $x=0$, a cauda dos coeficientes é polinomial e $F$ é racional.

## 6. Uma série de Ramanujan com coeficientes positivos

Nesta secção $A_k=\binom{2k}{k}^3$, $w_k=A_k/256^k$ e $R_n=\sum_{k<n}(6k+1)w_k$, com índices a partir de zero. Para $p>3$ primo, ponha-se $\delta=(-1)^{(p-1)/2}$. Usamos a [identidade de Ramanujan](https://arxiv.org/abs/1001.4453) e uma consequência da [supercongruência de Mao e Wen](https://arxiv.org/abs/1910.00779),

$$
R_\infty=4/\pi,\qquad R_p\equiv p\delta\pmod{p^2}.
$$

**Lema de perturbação.** Para pesos $(bk+c)/m^k$ com $m\ne0$, alterar os coeficientes de índices $r-1,r$ por $t(br+c)$ e $-tm(b(r-1)+c)$, respetivamente, acrescenta apenas à soma parcial de comprimento $r$ a quantidade $t(b(r-1)+c)(br+c)/m^{r-1}$. As duas alterações ponderadas anulam-se. Se $r$ é composto, todas as somas de comprimento primo ficam inalteradas. Para parâmetros inteiros preserva-se a integralidade. A função geradora muda por um polinómio, preservando a D-finitude.

**Aplicação.** Com $b=6,c=1,m=256,t=1$, usem-se simultaneamente $r=4,6$. Denotem-se por $B_k$ os novos coeficientes e por $T_n$ as novas somas.

| Índice | Original | Alteração | Final |
|---:|---:|---:|---:|
| 3 | 8000 | +25 | 8025 |
| 4 | 343000 | −4864 | 338136 |
| 5 | 16003008 | +37 | 16003045 |
| 6 | 788889024 | −7936 | 788881088 |

$$
T_n=R_n+d_4\mathbf1_{\{n=4\}}+d_6\mathbf1_{\{n=6\}},\qquad
d_4=\frac{475}{256^3},\quad d_6=\frac{1147}{256^5}.
$$

Os coeficientes são positivos. A soma é $4/\pi$, o crescimento da raiz é $64<256$ e $T_p=R_p$. Escolham-se $d_1=d_2=d_3=-1$ na notação de Sun e $(c_1,c_2,c_3)=(1,0,0)$. Na família binomial excluída pela revista, os índices 0 e 1 forçariam o fator exterior a ser 1 e o parâmetro interior a ser 0, pois $8=8+4x$. O índice 3 contradiz então essa representação. Para $k\ge7$ vale $(k+1)^3 B_{k+1}=8(2k+1)^3B_k$. Assim a função geradora é D-finita, sem se impor uma razão hipergeométrica regular em todos os índices.

**Teste direto com a primeira alteração isolada.** Já com apenas $r=4$, encontramos $T_4=21318555/256^3\equiv6\pmod7$ e $T_{28}\equiv0\pmod{49}$ por soma finita. Logo $T_{28}+7T_4\equiv42\pmod{49}$. A segunda alteração mantém este cálculo.


## 7. A constante dos blocos por inversão

Para todo o primo $p>3$, ponha-se $h=(p-1)/2$, $\delta=(-1)^h$, $w_k=\binom{2k}{k}^3/256^k$ e $R_n=\sum_{k<n}(6k+1)w_k$, começando em zero. As congruências são entre racionais com denominador primo com $p$.

**Resultado.** Para todo $n\ge1$,
$$
R_{np}\equiv p\delta R_n\pmod{p^2}.
$$
Na dupla perturbação da nota, isto determina exatamente os primos em que cada uma das truncaturas 4 e 6 falha.

### 7.1. Duas congruências e os seus limites de soma

Para $h=(p-1)/2$, escreva-se $V_h=\sum_{i=0}^h(3i+1)\binom{2i}{i}^3/16^i$. Aqui $V_h$ inclui o índice $h$, enquanto $R_n$ termina em $n-1$.

| Fonte | Resultado usado ou comparado |
|---|---|
| Van Hamme (J.2), [Ling Long, teorema 3, equação (2)](https://arxiv.org/pdf/0912.0197) | $R_{h+1}\equiv p\delta\pmod{p^4}$ |
| [Mao e Wen, teorema 1.1, (1.5)](https://arxiv.org/pdf/1910.00779) | $R_p\equiv p\delta-p^3 E_{p-3}\pmod{p^4}$ |
| [Guillera e Zudilin, teorema principal, (10)](https://arxiv.org/pdf/1004.4337) | $V_h\equiv p\pmod{p^3}$ |
| [Mao e Zhang, teorema 1.2, (1.3)](https://arxiv.org/pdf/1511.05553) | $V_h\equiv p+2\delta p^3 E_{p-3}\pmod{p^4}$ |

Os $E_j$ são números de Euler. Para $h<k<p$, o transporte em $k+k$ torna o cubo binomial divisível por $p^3$. Em ambas as séries podemos portanto trocar o limite superior $h$ por $p-1$ módulo $p^3$, sem garantia módulo $p^4$. Por exemplo, em $p=5$, $R_5-R_3\equiv125\pmod{625}$. Para a prova bastam Long e Guillera–Zudilin reduzidos módulo $p^2$.

### 7.2. A inversão que fixa o termo linear

Com $(a)_k$ a representar o fatorial crescente, defina-se
$$
F(t)=\sum_{k=0}^h(6k+1+6t)4^{-k}
\left(\frac{(1/2+t)_k}{(1+t)_k}\right)^3.
$$
Para $t\in p\mathbb Z_p$, os denominadores são unidades. A expansão dos produtos finitos dá
$$
F(t)\equiv F(0)+tL_p\pmod{p^2},\qquad
L_p=6\sum_{k=0}^h w_k[1+(6k+1)(H_{2k}-H_k)],
$$
onde $H_m=\sum_{s=1}^m1/s$. De facto, a derivada logarítmica do quociente antes do cubo em zero é $2(H_{2k}-H_k)$. Temos $F(0)\equiv R_p$.

Em $t=-p/2$, os parâmetros passam a $-h$ e $1/2-h$. Invertendo o índice por $k=h-i$, obtemos exatamente
$$
\frac{(-h)_{h-i}}{(1/2-h)_{h-i}}
=\frac{h!}{(1/2)_h}\frac{(1/2)_i}{i!},
\qquad 6(h-i)+1-3p=-2(3i+1).
$$
Como $(1/2)_i/i!=\binom{2i}{i}/4^i$, segue-se
$$
F(-p/2)=-2\,4^{-h}\left(\frac{h!}{(1/2)_h}\right)^3V_h.
$$
Basta reduzir o prefator módulo $p$, pois $p\mid V_h$. Temos $4^h\equiv1$ e $\binom{p-1}{h}\equiv(-1)^h$, logo $h!/(1/2)_h=4^h/\binom{p-1}{h}\equiv\delta$. Assim,
$$
p\delta-\frac p2 L_p\equiv -2p\delta\pmod{p^2},
\qquad \boxed{L_p\equiv6\delta\pmod p}.
$$

### 7.3. Blocos sem restrição sobre j

Para $j\ge0$, no produto $\binom{2jp}{jp}=\prod_{a=1}^{jp}(1+jp/a)$, os múltiplos de $p$ dão exatamente $\binom{2j}{j}$. Os restantes fatores têm produto 1 módulo $p^2$, pois cada bloco completo de resíduos não nulos tem soma de inversos nula módulo $p$. Portanto $w_{jp}\equiv w_j\pmod p$, mesmo quando $j\ge p$.

Para $0\le k\le h$, a razão exata $w_{jp+k}/w_{jp}$ é o fator de $F(jp)$ que multiplica o peso. Os restantes termos do bloco desaparecem módulo $p^3$ por transporte no primeiro algarismo. Assim,
$$
R_{(j+1)p}-R_{jp}\equiv w_{jp}F(jp)
\equiv w_j\,p\delta(1+6j)\pmod{p^2}.
$$
A última passagem só requer $w_{jp}$ módulo $p$ porque $F(jp)$ já é múltiplo de $p$. Somar os blocos prova o resultado.

### 7.4. Consequência para as quatro alterações

Substituir $\binom{2k}{k}^3$ nos índices $3,4,5,6$ somando, por ordem, $25,-4864,37,-7936$ altera apenas $R_4$ e $R_6$. As diferenças consecutivas cancelam-se aos pares depois da ponderação. As novas somas $T_n$ têm incrementos $d_4=475/256^3$ e $d_6=1147/256^5$. Para $n=4,6$, temos $T_{np}=R_{np}$ e
$$
\frac{T_{np}-p\delta T_n}{p}\equiv-\delta d_n\pmod p.
$$
Como $p\nmid n$, o quociente com denominador $(np)^2$ tem valoração $-1$ exatamente quando $p\nmid\operatorname{num}(d_n)$. Em $n=4$ passa apenas para $5,19$. Em $n=6$ passa apenas para $31,37$. Os conjuntos são disjuntos. Fora da sua união, falham ambas.

**Limite.** Para $p\mid n$, a congruência da série original módulo $p^2$ não garante integralidade após divisão por $(np)^2$. Seria preciso o módulo $p^{2+2v_p(n)}$.


**Histórico da prova.** A via anterior eliminava a constante comum por um determinante, com casos residuais em 5, 13, 8069 e 154279. A inversão dispensa essa enumeração.

## 8. Verificação e proveniência

**Correção numérica.** Para $x=-5/7$, os dois pisos são $-1$. A linha corrigida é $106\to111$. A perturbação é aplicada sempre.

| $x$ | $a_8$ | $\tilde a_8$ |
|---:|---:|---:|
| 0 | 68 | 73 |
| 72 | 0 | 5 |
| 9315/128 | 90 | 95 |
| −261/2 | 0 | 5 |
| 549/2 | 0 | 5 |
| 1/3 | 68 | 73 |
| −5/7 | 106 | 111 |
| 1000 | 92 | 97 |

O teste abaixo usa frações exatas. Para oito primos e $3\le r<60$, percorre todas as classes de $z_r$ módulo $p$ com um representante por classe, nas duas construções. O teste complementa a prova. As extensões desta nota não foram compiladas em Lean nem sujeitas a arbitragem externa. Não se reivindica prioridade bibliográfica.

<details>
<summary>Reproduzir os testes com Python 3</summary>

~~~python
from fractions import Fraction as F
def S(n,x,t):
 if n<3:return F(n==1)
 h=F(2*n*n*(n+1),2**n)
 return h*(x//h)+F(2*n*(n+1)*(1+n**4),2**n)+t*(n==9)*F(45,256)
for x in [F(0),F(72),F(9315,128),F(-261,2),F(549,2),F(1,3),F(-5,7),F(1000)]:
 def a(k,t):return F(2**k,k+1)*(S(k+1,x,t)-S(k,x,t))
 print(x,a(8,0),a(8,1))
 assert all(a(k,1).denominator==1 and a(k,1) for k in range(100))
for p in [3,5,7,11,13,17,19,23]:
 for r in range(3,60):
  h=F(2*r*r*(r+1),2**r)
  for t in (0,1):
   fails=[((S(p*r,h*z,t)-p*S(r,h*z,t))/(p*r)**2).denominator%p==0 for z in range(p)]
   universal=r%p==p-1 or (t and p==3 and r in (3,9))
   assert sum(fails)==(p if universal else p-1),(p,r,t,fails)
print("OK")
~~~

</details>

<details>
<summary>Segunda construção · testes da inversão e dos resíduos</summary>

~~~python
from fractions import Fraction as F
from math import comb
def w(k): return F(comb(2*k,k)**3,256**k)
def R(n): return sum((6*k+1)*w(k) for k in range(n))
assert (R(5)-R(3)-125).numerator%625==0
for p in range(5,200,2):
 if any(p%i==0 for i in range(2,int(p**0.5)+1)): continue
 h=p//2
 g=F(1)
 U=V=L=H=F(0)
 for k in range(h+1):
  L+=6*w(k)*(1+(6*k+1)*H)
  U+=(6*k+1-3*p)*g**3/4**k
  V+=(3*k+1)*w(k)*16**k
  H+=F(1,2*k+1)-F(1,2*k+2)
  if k<h: g*=F(2*k-2*h,2*k+1-2*h)
 assert U==-2*g**3*V/4**h
 assert (U-R(h+1)+p*L/2).numerator%p**2==0
 assert (L-6*(-1)**h).numerator%p==0
 for n,d,passes in [(4,F(475,256**3),(5,19)),(6,F(1147,256**5),(31,37))]:
  q=(R(n*p)-p*(-1)**h*(R(n)+d))/(n*p)**2
  assert (q.denominator%p!=0)==(p in passes)
print("OK")
~~~

</details>

### Contributos e fontes

- **Zhi-Wei Sun** formulou a conjetura 1.2 em [New series for powers of π and related congruences](https://arxiv.org/abs/1911.05456v10).
- **LuminaBench** publicou a construção de referência. Os [metadados](https://github.com/LuminaBench/solved-conjectures/blob/67c273b85056f77609232f1ee5d73dfd6ab084b6/solves/nonzero-prime-truncation-lift/meta.json) atribuem a produção ao GPT-6.2 Astra e a revisão ao Gemini 4 Neon High. O [relatório anterior](https://github.com/LuminaBench/solved-conjectures/blob/347db22c6da081a1b677fc55a617a0f8f0c1da2e/solves/prime-truncation-lift/verification.txt#L3) regista uma ressalva do Claude Opus 5.5 High sobre a soma zero. A construção posterior usa soma não nula. O motivo da substituição não está documentado nesse relatório.
- **Cláudio Ferreira** coordenou a investigação, reuniu as revisões e confrontou as versões. Os contributos de IA que se seguem referem-se à discussão desta nota.
- **Gemini** propôs variar o limite, estendeu a falha aos primos ímpares, identificou o índice 8, corrigiu a tabela e formulou o critério necessário e suficiente para a sequência inicial. **Claude** comunicou verificações numéricas e a revisão dos pesos e das ressalvas. **ChatGPT (G)** desenvolveu a obstrução em 5, a perturbação local, a família de multiplicadores, a prova unificada e os casos excecionais da sequência modificada, e executou os testes aqui incluídos.

- **Segunda construção.** ChatGPT propôs a alteração no comprimento 4. Claude examinou numericamente a série original e o efeito do deslocamento. Gemini propôs o lema geral e a segunda alteração no comprimento 6. ChatGPT desenvolveu a eliminação por determinante e verificou os primos excecionais por dois cálculos modulares. A coordenação e a circulação das revisões couberam a Cláudio Ferreira.

**Revisão de 28 de dezembro.** Claude sugeriu eliminar o determinante e apontou a referência (J.2). Gemini reviu os blocos e a inversão. G deduziu a inversão, conferiu as fontes e reuniu os dois testes. Créditos internos segundo o histórico fornecido, sem afirmação de prioridade. Os créditos dos modelos foram transcritos da nota anterior. Nesta revisão compararam-se as duas hipóteses da secção 4 no arXiv, na revista e nos ficheiros do LuminaBench.

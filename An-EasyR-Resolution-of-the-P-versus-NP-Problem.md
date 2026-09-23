### System of Equations

```math
\begin{gathered}
n\in\mathbb N, \qquad \Gamma_n=\{0,1,*\}^n, \qquad T_n=\{0,1\}^n, \\ 

|\Gamma_n|=3^n, \qquad |T_n|=2^n, \qquad u_0=(*,\ldots,*), \\ 
u\to v \iff \exists!i: u_i=*, \ v_i\in\{0,1\}, \ \forall j\ne i\;(u_j=v_j), \\ 

|E_n|=2n3^{n-1}, \\ 
G_F=(\Gamma_n,\to,Acc_F), \\ 
F\in SAT \iff u_0\leadsto Acc_F, \\ 
u\equiv_0v \iff Acc(u)=Acc(v), \\ 
u\equiv_{k+1}v \iff Acc(u)=Acc(v) \land Succ_{\Pi_k}(u)=Succ_{\Pi_k}(v), \\ 
Q_{\rm bis}=\Gamma_n/\equiv_{\rm bis}, \qquad q_{\rm bis}=|Q_{\rm bis}|, \\ 
A^\star= \{\text{uniform, effective, oracle-free, sound representations}\}, \\ 
\pi_A:\Gamma_n\to Q_A, \\ 
\pi_A(u)=\pi_A(v) \Rightarrow u\equiv_{\rm bis}v, \\ 
Dist(u,v) \iff \exists w\in W_n: Obs(u,w)\ne Obs(v,w), \\ 
Dist(u,v)\Rightarrow u\not\equiv_{\rm bis}v, \\ 
D_n\subseteq\Gamma_n, \qquad \forall u\ne v\in D_n:\ Dist(u,v), \\ 

|D_n|\le |Q_{\rm bis}|, \\ 
d_{\max}(n) = \max \{|D|:D\subseteq\Gamma_n,\ D\ {\rm pairwise\ distinguishable}\}, \\ 
d_{\max}(n)\ge2^{\Omega(n^\delta)} \Rightarrow |Q_{\rm bis}|\ge2^{\Omega(n^\delta)}, \\ 
R=R(A,n), \\ 
Easy_R= \{F:\exists A\in A^\star(F),\ R(A,n)\le poly(n)\}, \\ 
\forall M\in P_{\rm unif,det}\; \exists A_M\in A^\star: R(A_M,n)\le poly(n), \\ 
P\subseteq Easy_R, \\ 
C(M):M\mapsto A_M, \\ 
C_0\land C_1\land\cdots\land C_8 \land R(A,n)\le poly(n) \Rightarrow |Q_{\rm sound}(A,n)|\le poly(n), \\ 
C_0=\mathrm{ChargeExistence}, \quad C_1=\mathrm{EventBound}, \quad C_2=\mathrm{FiberBound}, \\ 
C_3=\mathrm{TransitionCost}, \quad C_4=\mathrm{InformationDensity}, \quad C_5=\mathrm{SemanticExactness}, \\ 
C_6=\mathrm{RepresentationCompleteness}, \quad C_7=\mathrm{ProgramToChargeLift}, \quad C_8=\mathrm{ResourceToQuotientTransfer}, \\ 
H\in NP, \\ 
\forall A\in A^\star(H): R(A,n)\ge2^{\Omega(n^\delta)}, \\ 
H\notin Easy_R, \\ 
P\subseteq Easy_R \land H\notin Easy_R \Rightarrow H\notin P \Rightarrow P\ne NP.
\end{gathered}
```

### Parameters

* $\delta$ — hardness exponent
* $n$ — input size
* $\Gamma_n$ — $3^n$ partial assignments
* $T_n$ — $2^n$ complete assignments
* $G_F$ — transition system
* $Acc_F$ — acceptance
* $Q_{\rm bis}$ — behavioural quotient
* $A^\star$ — admissible representations
* $Q_A$ — pre-quotient
* $R$ — resource/charge
* $W_n$ — witness space
* $D_n$ — distinguishable family
* $d_{\max}(n)$ — maximal distinguishability
* $Easy_R$ — induced easy class
* $C(M)$ — program-to-charge compiler
* $C_0, \ldots, C_8$ — TQ gates
* $H$ — candidate hard language

#PNP⁠ #PNPproblem #ClayMath #TheJustinSunPrize #TheMillenniumPrizeProblems

## Licensing
The source code and mathematical formulas in this repository are licensed under the GNU Affero General Public License v3 (AGPL-3.0). 
The text content is licensed under the CC BY-NC 4.0 License.
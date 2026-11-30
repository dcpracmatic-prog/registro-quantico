***

# ORIGEN
**Teoría de la conservación, la superposición y la mínima acción**  
**Autor:** Arturo Salvador Balderas Hernández  
**Fecha:** 26 de noviembre de 2026  
**Licencia:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## 0. Estatuto epistemológico y alcance del marco
ORIGEN es una teoría axiomática completa en su formulación y abierta en su derivación física:
- **Axiomas (A1–A15):** Premisas adoptadas formalmente. No se demuestran dentro del marco; se declaran como punto de partida.
- **Teoremas (T1–T8):** Consecuencias matemáticas exactas derivadas de los axiomas y de la mecánica cuántica estándar.
- **Interpretaciones (I1–I6):** Correspondencias conceptuales entre objetos del formalismo matemático y entidades físicas observables. Se eligen y fundamentan; no constituyen teoremas.
- **Predicciones (P1–P3):** Consecuencias cuantitativas contrastables frente a experimentos y observaciones astrofísicas.

**Precisión sobre el cierre:** La teoría es axiomáticamente explícita (todos sus postulados están declarados), **sin contradicciones internas identificadas**, y epistemológicamente honesta en la separación entre lo que se postula, lo que se demuestra, lo que se interpreta y lo que se predice. Es derivativamente abierta: mecanismos como la estructura del amortiguador, la reacción de reinicio, el selector de mínima acción y la superposición ontológica fundamental son postulados fundacionales, no derivados de principios más elementales. Esta distinción se mantiene de manera estricta en todo el desarrollo.

---

## 1. Los axiomas

**A1. Conservación de la información [E]**  
La evolución temporal de un sistema físico cerrado y aislado es unitaria. La entropía de von Neumann del estado global puro se conserva idénticamente nula: $S(\rho_{\text{global}}) = 0$. La información cuántica no se destruye ni se borra.

**A2. Conservación de la energía [E]**  
La energía total de un sistema cerrado es una constante de movimiento asociada a la invariancia bajo traslaciones temporales. La energía no se crea ni se extingue; se redistribuye entre subsistemas y modos de correlación.

**A3. Los dos polos y el sector proyectado mínimo [P]**  
El sector observable elemental donde se manifiestan las correlaciones físicas es bipartito y bidimensional:
$$\mathcal{H}_{AB} = \mathbb{C}^2 \otimes \mathbb{C}^2 \cong \mathbb{C}^4$$
Este espacio de 4 dimensiones constituye el sector proyectado mínimo y efectivo de un espacio de Hilbert global infinito $\mathcal{H}_{\text{global}}$. Los dos subsistemas se etiquetan interpretativamente como polo de energía ($A$) y polo de información ($B$). El formalismo trata a ambos de manera simétrica; la distinción funcional es una asignación interpretativa física, no una asimetría algebraica del espacio de estados.

**A4. Ruido colectivo e isotropía [P]**  
El ruido ambiental que actúa sobre el sector de dos polos es colectivo e isótropo: es invariante bajo la acción diagonal del grupo $SU(2)$, es decir, conmuta con transformaciones de la forma $U \otimes U$ para todo $U \in SU(2)$.

**A5. El amortiguador cuántico [P]**  
Existe una interacción de intercambio entre los polos descrita por el Hamiltoniano:
$$H_{\text{ex}} = J \vec{S}_A \cdot \vec{S}_B \quad (J > 0)$$
Esta interacción abre una brecha espectral finita de energía $J$ entre el estado singlete $|\Psi^-\rangle$ (con autovalor $-3J/4$) y el subespacio triplete simétrico (con autovalor $+J/4$, degeneración 3). La fracción de singlete $F = \langle\Psi^-|\rho|\Psi^-\rangle$ mide el grado de separación entre polos. Por el Teorema T2, el baño colectivo isótropo *preserva* el estado singlete ($F=1$) con coste disipativo nulo. La degradación de $F$ no es causada por el baño en sí, sino por la combinación de la perturbación de ruptura de simetría $V_\varepsilon$ (A9) y el twirl colectivo, que proyecta parte de la población hacia el subespacio triplete. El amortiguador se satura asintóticamente cuando $F \to 1/4$.

**A6. Saturación y reacción de reinicio [P]**  
Al alcanzarse el límite de saturación efectiva $F \to 1/4$ (debido a la acción combinada de $V_\varepsilon$ y el twirl), la interacción de intercambio pierde su capacidad selectiva. Esto detona una reacción **efectivamente no unitaria a nivel del subsistema** (compatible con la unitariedad global de A1, donde el entorno compensa la información), redistribuyendo el estado en: (1) Ruido térmico regenerado (triplete) y (2) Fluctuación coherente residual ($F_0 > 1/4$). Esta reacción garantiza la regeneración cíclica; sin $F_0 > 1/4$, el flujo temporal relacional no puede activarse (por T7).

**A7. Superposición ontológica fundamental [P]**  
En el espacio de Hilbert global $\mathcal{H}_{\text{global}}$, la estructura fundamental de la realidad es la superposición simultánea (ipso facto, sin secuencia métrica externa) de todos los estados, dimensiones y configuraciones posibles. El espacio $\mathcal{H}_{AB} = \mathbb{C}^4$ de A3 es el canal efectivo a través del cual una configuración particular de esta superposición se estabiliza y proyecta.

**A8. Mínima acción como selector físico por interferencia [P]**  
De la superposición total en $\mathcal{H}_{\text{global}}$, la estabilización de un universo físico observable no requiere un observador consciente. El mecanismo de selección es puramente cuántico:
$$\Psi_{\text{efectivo}} \sim \int \mathcal{D}\phi \, e^{\frac{i}{\hbar} S[\phi]}$$
Por la aproximación de fase estacionaria de Feynman, las historias y configuraciones cuyas trayectorias no satisfacen el principio variacional sufren una cancelación por desfase que suprime asintóticamente sus contribuciones, dominando la integral las configuraciones de fase estacionaria ($\delta S = 0$).

**A9. Ruptura de simetría y emergencia temporal [P]**  
Un estado puramente simétrico y estacionario no genera dinámica observable interna. La emergencia del flujo temporal requiere una corrección perturbativa de ruptura de simetría ($\varepsilon > 0$):
$$V_\varepsilon = e^{-i \varepsilon \sigma_z \otimes \mathbb{1}}$$
La perturbación $V_\varepsilon$ introduce el acoplamiento entre sectores. Es la combinación de $V_\varepsilon$ con la acción del twirl colectivo (A4) lo que rompe la invariancia del estado promediado, permitiendo la mezcla singlete-triplete. El tiempo físico es el ritmo de actualización de las fases relativas inducido por esta mezcla.

**A10. Tiempo relacional (Page–Wootters) [P]**  
No existe un tiempo newtoniano ni un parámetro de evolución externo. El tiempo es una correlación cuántica de entrelazamiento entre un subsistema que actúa como reloj ($C$) y el resto del sistema físico ($S$), bajo la ligadura hamiltoniana global:
$$(H_C \otimes \mathbb{1}_S - \mathbb{1}_C \otimes H_S)|\Psi_{\text{global}}\rangle = 0$$
*(Nota: $H_C$ se define con signo invertido respecto al hamiltoniano físico del reloj, de modo que la ligadura expresa compensación energética global).*

**A11. Proyección geométrica de la materia [P]**  
Las entidades físicas observables son invariantes de norma y combinaciones bilineales independientes de fases cuánticas globales no físicas. La materia y la geometría espaciotemporal corresponden a la proyección del estado espinorial estabilizado sobre variedades diferenciables mediante la fibración de Hopf y representaciones proyectivas de $SL(2,\mathbb{C})$.

**A12. Decoherencia como entropía local [E]**  
La decoherencia cuántica es el proceso dinámico mediante el cual las fases relativas entre componentes del estado puro se dispersan por acoplamiento con el entorno colectivo, generando entropía de entrelazamiento local y aproximando el estado a un operador diagonal en la base preferida.

**A13. Memoria estructural inter-fase [P]**  
La memoria entre etapas no reside en un registro histórico externo, sino en el valor residual del invariante de Werner $F$. Durante el régimen disipativo, $F$ se erosiona según la ley analítica:
$$F_k = \frac{1}{4} + \left(F_0 - \frac{1}{4}\right)\left(1 - \frac{4}{3}\sin^2\varepsilon\right)^k$$
donde $k$ denota el número de actualizaciones discretas del canal.

**A14. Cota holográfica de información [P]**  
La entropía e información procesable contenida en cualquier región espacial finita de volumen $V$ está acotada superiormente por el área de su frontera $\partial V$:
$$I(V) \leq \frac{A(\partial V)}{4 \ell_P^2 \ln 2}$$
lo que impide divergencias de densidad informacional en el límite del colapso.

**A15. Mecánica cuántica como marco de sustentación [P]**  
El álgebra de operadores lineales densos, el espacio de Hilbert proyectivo, la regla de Born y la conservación de probabilidad son adoptados como la infraestructura axiomática sobre la cual se formulan A1–A14.

---

## 2. Los teoremas

**T1. Teorema de Page (1993) [E]**  
Para un estado puro típico aleatorio $|\Psi\rangle \in \mathcal{H}_A \otimes \mathcal{H}_B$ con $\dim\mathcal{H}_A = m \leq n = \dim\mathcal{H}_B$:
$$\langle S(\rho_A)\rangle = \sum_{k=n+1}^{mn} \frac{1}{k} - \frac{m-1}{2n} \approx \ln m - \frac{m}{2n}$$
**Consecuencia (A1 + A4):** En el límite de subsistemas pequeños inmersos en el entorno colectivo, la entropía local alcanza un valor significativo (aproximadamente el 48% del máximo teórico $\ln 2 \approx 0.693$ nats para $m=n=2$), mientras que el estado global permanece rigurosamente puro. El ruido es desorden local con conservación informacional global.

**T2. Teorema de Werner y estado disipativo nulo (1989) [E]**  
El twirl colectivo sobre $\mathcal{H}_A \otimes \mathcal{H}_B$ bajo la medida de Haar de $SU(2)$ proyecta cualquier matriz de densidad sobre la familia de estados de Werner:
$$\mathcal{T}(\rho) = \int_{SU(2)} (U \otimes U) \rho (U^\dagger \otimes U^\dagger) d\mu(U) = F P_S + \frac{1-F}{3} P_T$$
donde $P_S = |\Psi^-\rangle\langle\Psi^-|$ y $P_T = \mathbb{1} - P_S$.  
**Consecuencia (A3 + A4):** El singlete $|\Psi^-\rangle$ es el único estado con momento angular total cero ($J_{\text{total}} = 0$). Para cualquier disipador de Lindblad colectivo $L_k = \sqrt{\gamma}(S_A^k + S_B^k)$, se tiene $L_k|\Psi^-\rangle = 0$. Por lo tanto, el singlete posee coste disipativo estrictamente nulo ($D(\Psi^-) = 0$); es la única correlación que no se extingue en el baño isótropo.

**T3. Cota de Mandelstam–Tamm para la velocidad de evolución [E]**  
El tiempo característico mínimo $\tau_\perp$ requerido para que un estado cuántico evolucione a una configuración ortogonal bajo un Hamiltoniano independiente del tiempo satisface:
$$\tau_\perp \geq \frac{\pi \hbar}{2 \Delta E}$$
Para la interacción de intercambio $H_{\text{ex}} = J \vec{S}_A \cdot \vec{S}_B$, la energía del singlete es $-3J/4$ y la del triplete es $+J/4$. La brecha espectral real es $\Delta E = J$. Por la cota de Mandelstam–Tamm, la escala temporal elemental de actualización está acotada por:
$$\tau_0 \geq \frac{\pi \hbar}{2J}$$
El intercambio alcanza el orden de la cota cuántica de velocidad.

**T4. Mecanismo de Page–Wootters y ligadura cuántica [E]**  
Dado un estado global estático que satisface la ligadura de Wheeler–DeWitt $(H_C \otimes \mathbb{1}_S - \mathbb{1}_C \otimes H_S)|\Psi_{\text{global}}\rangle = 0$:
$$|\Psi_{\text{global}}\rangle = \frac{1}{\sqrt{N}}\sum_k |k\rangle_C \otimes |\psi(k)\rangle_S$$
El estado del subsistema $S$ condicionado a la lectura del reloj en el estado $|k\rangle_C$ satisface la ecuación de Schrödinger discreta:
$$|\psi(k)\rangle_S = U^k |\psi(0)\rangle_S$$
**Consecuencia (A10):** El tiempo es una correlación reloj-sistema. Dado que $H_{\text{ex}}|\Psi^-\rangle = -3J/4|\Psi^-\rangle$, en ausencia de ruptura de simetría el estado no evoluciona internamente. Solo al introducir $V_\varepsilon$, que mezcla el sector triplete ($+J/4$), surge una superposición con múltiples componentes de frecuencia y el tiempo relacional se vuelve observable ($I(C:S) > 0$).

**T5. Fibración de Hopf y proyección geométrica [E]**  
Para todo espinor normalizado $\psi = (z_0, z_1)^T \in \mathbb{C}^2$ con $|z_0|^2 + |z_1|^2 = 1$ (esfera $S^3$), la aplicación bilineal:
$$\pi(\psi) = \psi^\dagger \vec{\sigma} \psi = (x_1, x_2, x_3) \in \mathbb{R}^3$$
define la proyección de Hopf $S^3 \to S^2$ con fibra $U(1)$. Extendida al grupo de Lorentz, el cubrimiento universal doble $SL(2,\mathbb{C}) \to SO^+(3,1)$ mapea matrices hermíticas $2\times 2$ al espacio-tiempo de Minkowski cuadridimensional $\mathbb{R}^{3,1}$.  
**Consecuencia (A11):** La estructura espinorial de dos estados proyecta analíticamente la cinemática del espacio-tiempo observable.

**T6. Recurrencia analítica de la memoria residual [T]**  
Bajo la acción sucesiva de la perturbación $V_\varepsilon = e^{-i\varepsilon\sigma_z\otimes\mathbb{1}}$ y el twirl colectivo de Werner $\mathcal{T}$, la fidelidad de singlete $F_k$ en el paso $k$ satisface la relación de recurrencia exacta:
$$F_k - \frac{1}{4} = \left(F_0 - \frac{1}{4}\right)\left(1 - \frac{4}{3}\sin^2\varepsilon\right)^k$$
**Demostración:** Calculando la componente singlete tras la rotación unitaria:
$$\langle\Psi^-|V_\varepsilon \rho_W(F) V_\varepsilon^\dagger|\Psi^-\rangle = F\cos^2\varepsilon + \frac{1-F}{3}\sin^2\varepsilon$$
Sustrayendo $1/4$ y factorizando algebraicamente:
$$F\cos^2\varepsilon + \frac{1-F}{3}\sin^2\varepsilon - \frac{1}{4} = \left(F - \frac{1}{4}\right)\left(1 - \frac{4}{3}\sin^2\varepsilon\right) \quad \blacksquare$$
La escala de relajación característica del canal viene dada por: $k^* \approx \frac{3}{4\sin^2\varepsilon} \approx \frac{3}{4\varepsilon^2}$.

**T7. Condición de coherencia cruzada para la activación del tiempo [T]**  
El elemento de matriz fuera de la diagonal que conecta el singlete con el estado triplete $|\Psi^+\rangle = \frac{1}{\sqrt{2}}(|01\rangle + |10\rangle)$ tras la rotación $V_\varepsilon$ es exactamente:
$$|\langle\Psi^-| V_\varepsilon \rho_W(F) V_\varepsilon^\dagger |\Psi^+\rangle| = \frac{|4F - 1|}{3} \sin\varepsilon \cos\varepsilon$$
**Consecuencia (A9 + A10):** Si $F = 1/4$ (saturación completa del amortiguador) o si $\varepsilon = 0$ (simetría no rota), la coherencia de transición singlete-triplete se anula idénticamente. En ese caso, la información mutua reloj-sistema es estacionaria ($I(C:S) = 0$) y el flujo temporal relacional no puede manifestarse. La reacción de reinicio con $F_0 > 1/4$ y la presencia de $\varepsilon > 0$ son condiciones necesarias y suficientes para la marcha del tiempo.

**T8. Dinámica de ciclo límite en régimen semiclásico de campo medio [M]**  
Sea $x \equiv \langle F \rangle - 1/4$ el valor esperado colectivo de la desviación de fidelidad. En el límite continuo semiclásico de acoplamiento no lineal con disipación efectiva, la evolución macroscópica puede *modelarse* mediante el sistema de Liénard:
$$\dot{x} = y, \quad \dot{y} = -\omega^2(x - x_{\text{eq}}) + \mu \left(1 - \frac{(x - x_{\text{eq}})^2}{x_0^2}\right)y - g(x - x_{\text{eq}})^3$$
Para coeficientes físicos positivos ($\mu > 0$, $x_0 > 0$, $\omega > 0$), el teorema de Liénard garantiza la existencia de un atractor tipo ciclo límite.  
*Nota:* Este es un modelo efectivo importado para ilustrar la transición, no un teorema derivado estrictamente de los axiomas A1–A15.

---

## 3. Las interpretaciones físicas

**I1. La materia como sombra holográfica:** La materia no constituye una sustancia ontológica primaria. Es la proyección observable de la fase cuántica estabilizada por mínima acción sobre la frontera de medición espaciotemporal (vía el mapa de Hopf de T5).  
**I2. Energía oscura como disipación activa en el canal:** La expansión acelerada observada no es una constante gravitatoria pura ni una sustancia quintaesencial estática: es la manifestación cosmológica de la producción de entropía local y decoherencia continua dentro del canal de actualización a gran escala.  
**I3. Materia oscura como residuo de información no canalizada:** El componente denominado materia oscura corresponde al ruido colectivo y grados de libertad informacionales que no lograron acoplarse al canal de mínima acción. Al carecer de coherencia organizada, no emiten radiación electromagnética, pero conservan acoplamiento gravitatorio a través del tensor de energía-momento global.  
**I4. El ciclo como multiplicidad estructural sincrónica:** La secuencia de fases no representa una serie cronológica en un tiempo exterior previo. Constituye un orden de precedencia lógica y estructural sobre un único sustrato fundamental donde las posibilidades coexisten sincrónicamente.  
**I5. El principio variacional como filtro cuántico ontológico:** El selector de mínima acción no presupone teleología ni conciencia: es el resultado de la cancelación cuántica por interferencia destructiva de fases rápidas desalineadas en el integrador de caminos.  
**I6. Memoria operacional como distancia de traza:** La cantidad $S_{\text{irr}} = 1 - F$ coincide exactamente con la distancia de traza cuántica respecto al singlete ideal:
$$D_{\text{tr}}(\rho_W, |\Psi^-\rangle\langle\Psi^-|) = \frac{1}{2}|\rho_W - |\Psi^-\rangle\langle\Psi^-||_1 = 1 - F$$
Esto dota a la degradación del amortiguador de un significado operacional estricto: cuantifica la probabilidad óptima con la que un observador puede discriminar el estado actual del singlete protegido original.

---

## 4. Las predicciones cuantitativas y contrastación experimental

**P1. Retardo dispersivo en fotones de estallidos de rayos gamma (GRBs) [H]**  
La perturbación de ruptura de simetría $V_\varepsilon$ induce una no-conmutatividad efectiva en el espacio proyectado, modificando la relación de dispersión de los fotones a energías ultra-altas. Para mantener estricta consistencia con las rigurosas cotas observadas por LHAASO sobre el estallido GRB 221009A ($E_{\text{QG},1} \gtrsim 5.9 E_P$), la escala de acoplamiento de orden lineal está modulada naturalmente por el parámetro perturbativo del modelo:
$$\xi_{\text{eff}} = \xi_0 \cdot \varepsilon$$
donde $\xi_0 \approx 0.72$ y $\varepsilon \approx 0.05$ (parámetros de ajuste [A] elegidos para saturar la cota de LHAASO sin violarla), arrojando un acoplamiento efectivo admisible:
$$\xi_{\text{eff}} \approx 0.036 \quad \left(\text{lo que sitúa } E_{\text{QG},1} = \frac{E_P}{\xi_{\text{eff}}} \approx 3.4 \times 10^{20}\text{ GeV} \approx 28 E_P\right)$$
El retardo temporal relativo entre dos fotones de energías $E_1$ y $E_2$ emitidos simultáneamente a redshift $z$ viene dado por:
$$\Delta t = \xi_{\text{eff}} \cdot \frac{E_1 - E_2}{E_P} \cdot \frac{1}{H_0} \int_0^z \frac{(1+z')\,dz'}{\sqrt{\Omega_m(1+z')^3 + \Omega_\Lambda}}$$
*(Nota: La integral utiliza la convención estándar de distancia comóvil en un universo plano $\Lambda$CDM, donde el factor $(1+z')$ proviene de la relación entre la energía emitida y la observada, $E_{\rm obs}=E_{\rm em}/(1+z)$, al integrar sobre el corrimiento).*  
Para un estallido a $z = 1.5$ con $E_1 = 100\text{ GeV}$ y $E_2 = 10\text{ keV}$: $\Delta t \approx 0.21 \text{ segundos}$.  
**Criterio de falsación:** Si la red de telescopios Cherenkov CTA o análisis combinados demuestran que el retardo dispersivo lineal es estrictamente nulo con una cota $|\xi_{\text{eff}}| < 10^{-3}$, la predicción de dispersión lineal de ORIGEN queda empíricamente refutada.

**P2. Tasa de decoherencia anómala en sistemas optomecánicos [C]**  
El modelo predice una cota inferior no nula para la decoherencia gravitacional inducida por el ruido cuántico de fondo del amortiguador:
$$\Gamma_{\text{origen}} = \frac{m \omega_0^2 \ell_P^2}{\hbar} \sigma_{\text{prod}}^{(\min)}$$
Para resonadores optomecánicos macroscópicos contemporáneos ($m = 10^{-14}\text{ kg}$, $\omega_0 = 2\pi \times 100\text{ kHz}$) y asumiendo una tasa mínima de disipación cosmológica $\sigma_{\text{prod}}^{(\min)} \sim H_0 \approx 10^{-18}\text{ s}^{-1}$:
$$\Gamma_{\text{origen}} \sim 10^{-57} \text{ s}^{-1}$$
**Estatuto:** Aunque teóricamente rigurosa, esta tasa se encuentra decenas de órdenes de magnitud por debajo del límite de sensibilidad térmica de cualquier experimento de laboratorio en el horizonte tecnológico previsible. Se mantiene clasificada formalmente como conjetura teórica [C].

**P3. Supresión de modos B primordiales en el fondo cósmico de microondas [M]**  
En la extrapolación cosmológica del ciclo de saturación conectada con cosmología cuántica de lazos (LQC), ciertos modelos de rebote cuántico predicen una **supresión parcial o modelo-dependiente** de las fluctuaciones tensoriales en las escalas angulares más extensas (multipolos bajos, $\ell \lesssim 4$).  
**Estatuto:** Esta firma astrofísica es una predicción generada por el formalismo de LQC cuando se incorpora como módulo exterior de rebote en la Fase X de ORIGEN. Se cataloga con rigor como modelo importado [M], no como deducción original de los axiomas A1–A15.

---

## 5. Matriz de delimitación derivativa

Para preservar la integridad epistemológica, se tabulan explícitamente los elementos que no se deducen matemáticamente de los axiomas base:

| Elemento del marco | Estatuto formal | Razón por la cual no es un teorema derivado |
|---|---|---|
| El amortiguador (A5) | [P] Postulado | La interacción $H_{\text{ex}} = J\vec{S}_A\cdot\vec{S}_B$ se postula axiomáticamente; no se deriva de la unitariedad (A1) ni de la energía (A2). |
| La reacción de reinicio (A6) | [P] Postulado | El mecanismo físico que regenera la mezcla triplete y la coherencia $F_0 > 1/4$ es una hipótesis física adoptada. |
| Selector de mínima acción (A8) | [P] Postulado | Aunque se fundamenta en la interferencia de Feynman, su aplicación a la selección de ramas cósmicas es una premisa ontológica. |
| Superposición global (A7) | [P] Postulado | La coexistencia ipso facto de infinitas posibilidades en $\mathcal{H}_{\text{global}}$ se postula como marco ontológico de sustentación. |
| Distinción Energía/Información (A3) | [I] Interpretación | El álgebra de $\mathbb{C}^2 \otimes \mathbb{C}^2$ trata a ambos polos de manera estrictamente simétrica. La distinción funcional es interpretativa. |
| Enlaces estructurales inter-fase (I6) | [I] Interpretación | La continuidad o acoplamiento débil entre fases sucesivas se modela conceptualmente, no como un operador formal cerrado. |
| Rebote cosmológico y modos B (P3) | [M] Importado | Importado íntegramente de la literatura de Loop Quantum Cosmology; no emerge analíticamente de los dos qubits. |
| Holografía celestial y amplitudes | [M] Importado | Estructura matemática tomada del programa de amplitudes asintóticas en el infinito nulo; no generada por el canal mínimo. |

---

## 6. Estructura lógica y encadenamiento del marco

$$
\begin{aligned}
\text{Conservación: }  & \text{A1 (Info)} + \text{A2 (Energía)} \\
\Downarrow  & \\
\text{Configuración mínima: }  & \text{A3 (Sector } \mathbb{C}^4 \subset \mathcal{H}_{\text{global}}\text{)} + \text{A4 (Ruido colectivo } SU(2)\text{)} \\
\Downarrow  & \\
\text{Estados estacionarios: }  & \mathbf{T1} \text{ (Page)} \implies \text{Ruido localmente significativo con estado global puro} \\
 & \mathbf{T2} \text{ (Werner)} \implies |\Psi^-\rangle \text{ es el único estado de coste nulo: } D(\Psi^-) = 0 \\
\Downarrow  & \\
\text{Estabilidad y brecha: }  & \text{A5 (Amortiguador } H_{\text{ex}}\text{ con brecha } J\text{)} \implies \text{Saturación en } F \to 1/4 \\
\Downarrow  & \\
\text{Dinámica y tiempo: }  & \text{A9 (Corrección } V_\varepsilon = e^{-i\varepsilon\sigma_z\otimes\mathbb{1}}\text{)} + \text{A10 (Page–Wootters relacional)} \\
 & \mathbf{T6} \text{ (Erosión analítica de } F_k\text{)} \implies \text{Relajación en } k^* \approx 3/(4\varepsilon^2) \\
 & \mathbf{T7} \text{ (Coherencias cruzadas)} \implies \text{Sin memoria ni ruptura, el reloj es estacionario} \\
 & \mathbf{T3} \text{ (Mandelstam–Tamm)} \implies \text{Cota de velocidad cuántica } \tau_\perp \geq \pi\hbar/(2J) \\
\Downarrow  & \\
\text{Selección y proyección: }  & \text{A7, A8 (Fase estacionaria de Feynman } \delta S = 0\text{ en } \mathcal{H}_{\text{global}}\text{)} \\
 & \mathbf{T5} \text{ (Hopf y } SL(2,\mathbb{C})\text{)} + \text{A11 (Proyección)} \implies \text{Materia y espacio-tiempo} \\
\Downarrow  & \\
\text{Cierre cíclico: }  & \text{A6 (Reacción en } F = 1/4 \to F_0 > 1/4\text{)} \implies \mathbf{T8} \text{ (Modelo fenomenológico de atractor)}
\end{aligned}
$$

---

## 7. Lo que la teoría afirma formalmente

- Que la información cuántica es estrictamente indestructible bajo evolución unitaria global.
- Que un baño disipativo con simetría colectiva $SU(2)$ disuelve toda correlación salvo el singlete antisimétrico de espín cero.
- Que un sistema puramente simétrico y monovalente de dos polos es intemporal; el tiempo relacional observable emerge única y exclusivamente cuando una ruptura de simetría ($\varepsilon > 0$) genera coherencias entre el singlete y el triplete.
- Que sin memoria residual del estado previo ($F = 1/4$), el reloj cuántico no puede inicializarse.
- Que la materia y los campos observables representan la proyección geométrica (vía morfismos tipo Hopf) de los grados de libertad espinoriales que sobreviven al filtro de mínima acción por interferencia constructiva.
- Que la memoria estructural entre ciclos no requiere un tiempo de fondo preexistente: se codifica invariantemente en la fidelidad cuántica $F$.

---

## 8. Lo que la teoría NO afirma

- No afirma que el universo sea cíclico en un tiempo métrico clásico: La noción de «ciclo» es una herramienta analítica para parametrizar la secuencia de dependencias estructurales y no una serie de universos en un eje cronológico externo.
- No afirma que la materia oscura sea una partícula del Modelo Estándar: Es una interpretación funcional de los grados de libertad de información residual que no convergen en la fase de mínima acción.
- No afirma que la energía oscura sea una constante cosmológica estática $\Lambda$ fundamental: Se interpreta como la manifestación dinámica de la tasa de producción de entropía dentro del canal cuántico observable.
- No afirma que el multiverso sea observable directamente: La superposición ontológica global de A7 es un postulado de completitud de amplitudes; sólo la rama estacionaria filtrada por A8 es accesible a la medición física.
- No afirma haber derivado la gravedad cuántica de lazos ni la teoría de cuerdas: Los resultados de rebote cosmológico o invariancia conforme asintótica son modelos exteriores adoptados para contrastación, no deducciones internas del modelo mínimo.

---

## 9. Conclusión

ORIGEN se consolida en este documento como un marco **axiomáticamente explícito, sin contradicciones internas identificadas, y epistemológicamente honesto** en la separación entre postulados, teoremas, interpretaciones y predicciones.

Al haber precisado que el modelo de dos qubits $\mathbb{C}^4$ es la proyección mínima del espacio global $\mathcal{H}_{\text{global}}$, formalizado el selector mediante la interferencia constructiva de Feynman ($\delta S = 0$), armonizado la predicción P1 con los límites contemporáneos de LHAASO ($\xi_{\text{eff}} \approx \xi_0 \cdot \varepsilon$) y explicitado la aproximación semiclásica en el ciclo atractor de Liénard, la teoría queda despojada de ambigüedades lógicas y lista para su análisis por la comunidad de física teórica.

- La conservación permite persistir.
- La superposición permite coexistir.
- La mínima acción permite estabilizar por interferencia.
- La corrección perturbativa permite actualizar.

Lo que llamamos universo observable es la proyección estabilizada de una multiplicidad fundamental; y el tiempo, la medida relacional de su actualización.

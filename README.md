# Torre Treliçada em 3D — Base Engastada vs. Rotulada & FLT (ABNT NBR 8800)

🔗 **Acesse a experiência 3D interativa (GitHub Pages):**  
**[https://gustavopmenezes.github.io/torre-base-engastada-flt-3d/](https://gustavopmenezes.github.io/torre-base-engastada-flt-3d/)**

---

## Sobre o Projeto

Reconstrução forense e interativa em **Three.js (WebGL)** criada a partir de 4 capturas de uma torre de vigia metálica autoportante na neve, respondendo à pergunta inicial:

> *"rotulada ou engastada? consegue explicar nomes e reconstruir em 3D o flt e o motivo de ser assim?"*

### O que você encontra na aplicação
1. **Popup Inicial com os 4 Prints Originais & Realce Noturno:** galeria ampliável das capturas originais com filtro de brilho/contraste para enxergar as 3 linhas de parafusos, a luva trapezoidal e a chapa central em escudo.
2. **Tour Guiado em 8 Slides Percorrendo o Modelo 3D (`←` / `→`):**
   - **Slide 1:** Enquadramento original da cena e veredito (**Base Engastada**).
   - **Slide 2:** Pedestal / Fuste tronco-piramidal de concreto com 3 frisos horizontais.
   - **Slide 3:** Luva irrigecida com chapas trapezoidais + 3 níveis verticais de parafusos.
   - **Slide 4:** **Raio-X da Fundação** — espera chumbada (*stub*), chumbadores e binário resistente ($T \leftrightarrow C$) contra $M = V \cdot e$.
   - **Slide 5:** O *"pescoço livre"* (excentricidade $e$ para passagem sob a torre) e as chapas de nó ortogonais (*gussets* a 90°).
   - **Slide 6:** **Simulação 3D Ao Vivo** — Base Engastada (dupla curvatura, $\theta=0$) vs. Base Rotulada (pino, efeito *"perna de pau"* com deslocamento ~4× maior).
   - **Slide 7:** **Reconstrução 3D da FLT (Flambagem Lateral com Torção)** — fuga lateral da mesa comprimida ($\Delta u$) acoplada à torção ($\phi$), e como o nó central corta $L_b \to L/2$ (multiplicando $M_{cr}$ em até 4×).
   - **Slide 8:** Entrada automática no **Modo Andar pela Obra (3ª / 1ª Pessoa)**.
3. **Clique em Qualquer Peça 3D:** zoom suave automático + destaque pulsante em Raio-X + **Ficha Técnica NBR 8800** completa.
4. **Modo Andar pela Obra (`WASD` / Setas + Mouse estilo Minecraft):** caminhe com o avatar engenheiro por baixo da travessa entre os pedestais, suba nos blocos de concreto (`Espaço`) ou ative o **Voo Livre (`Espaço × 2`)** até a plataforma superior (+9,80 m).

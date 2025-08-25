---

# Diário de Bordo do Desenvolvedor

> Registro resumido e objetivo dos aprendizados que levaram o **Mata Mosquito v2.0** do protótipo ao padrão-ouro.
> Formato inspirado nas anotações da Udemy: **tempo → título → código → insight**.

**Navegação:**

* 🏠 [[Home](https://chatgpt.com/c/index.html)](index.html)
* 📖 [[Filosofia de Desenvolvimento](https://chatgpt.com/c/filosofia.html)](filosofia.html)
* 📝 Diário (você está aqui)

---

## Lição 232 — Criação e Posicionamento de Elementos Dinâmicos

**⏱️ 5:38**

```js
// Dimensões do palco
var largura = window.innerWidth
var altura  = window.innerHeight

// Posições aleatórias, evitando negativos (ternário)
var posicaoX = Math.random() * largura
var posicaoY = Math.random() * altura
posicaoX = posicaoX < 0 ? 0 : posicaoX
posicaoY = posicaoY < 0 ? 0 : posicaoY

// Criação dinâmica do alvo
var mosquito = document.createElement('img')
mosquito.src = 'imagens/mosquito.png'
mosquito.className = 'mosquito1'
mosquito.style.left = posicaoX + 'px'
mosquito.style.top  = posicaoY + 'px'
mosquito.style.position = 'absolute'

document.body.appendChild(mosquito)
```

**📌 Insight:** Primeira grande virada: **DOM dinâmico** + `Math.random()` (0 → \~1) com `window.innerWidth/Height`.
**Aplicado:** posicionamento do alvo em qualquer viewport.

---

## Lição 233 — Tamanhos Randômicos

**⏱️ 6:23**

```js
function tamanhoAleatorio() {
  var classe = Math.floor(Math.random() * 3)
  switch (classe) {
    case 0: return 'mosquito1'
    case 1: return 'mosquito2'
    case 2: return 'mosquito3'
  }
}
```

```css
.mosquito1 { width: 50px; height: 50px; }
.mosquito2 { width: 70px; height: 70px; }
.mosquito3 { width: 90px; height: 90px; }
```

**📌 Insight:** Uso de `return` torna `break` redundante no `switch`.
**Aplicado:** rejogabilidade via **variação de tamanho**.

---

## Lição 236 — Criando o Cenário (Espelhamento)

**⏱️ 2:48**

```css
/* Orientações visuais do sprite */
.ladoA { transform: scaleX(1); }
.ladoB { transform: scaleX(-1); }
```

**📌 Insight:** espelhamento horizontal com `scaleX()` para dar variedade visual.
**Aplicado:** mosquito vira “para os dois lados”.

---

## Lição 237 — Controlando Pontos de Vida

**⏱️ 6:31**

```js
// Se já existe um mosquito e não foi clicado, perde vida
if (document.getElementById('mosquito')) {
  document.getElementById('mosquito').remove()
  document.getElementById('v' + vidas).src = 'imagens/coracao_vazio.png'
  vidas++
}

// Game over
if (vidas > 3) {
  alert('Interromper o jogo (game over)')
}
```

**📌 Insight:** `remove()` evita duplicidade; feedback visual trocando `src` dos corações.
**Aplicado:** loop de jogo limpo + sistema de vidas.

---

## Lição 239 — Cronômetro

**⏱️ 8:45**

```js
// Ao iniciar a fase
ajustaTamanhoPalcoJogo()

var cronometro = setInterval(function () {
  tempo -= 1
  document.getElementById('cronometro').innerHTML = tempo
}, 1000)

// Ao terminar a fase ou sair da tela
clearInterval(cronometro) // remove da memória
```

**📌 Insight:** `setInterval` + atualização do DOM, e **sempre** `clearInterval` ao finalizar.
**Aplicado:** tempo decrescente e fim de partida determinístico.

---

## Lição 242 — Nível de Dificuldade via URL

**⏱️ 1:00**

```js
// Navegação com parâmetro
window.location.href = 'app.html?nivel=normal'
```

```js
// Leitura do parâmetro na página do jogo
var nivel = window.location.search.replace('?', '') // ex.: "nivel=normal"
```

**📌 Insight:** Query string para **passar estado entre páginas**.
**Aplicado:** seleção de dificuldade no menu → configuração do jogo.

---

## Lição 243 — Ajustes Finais (UX do Cursor)

**⏱️ 2:08**

```css
html {
  cursor: url(imagens/mata_mosquito.png) 30 30;
  /* offset 30x30 para alinhar o hotspot */
}
```

**📌 Insight:** polimento visual; o cursor-imagem melhora a imersão sem afetar lógica.
**Aplicado:** UX final.

---

## Notas CSS Complementares (Curso CSS3)

### 46 — Modelo de Caixa (Margin Collapse)

* Margens verticalmente **colapsam**: entre dois blocos, prevalece a **maior** (ex.: 30px e 20px → resultado = 30px, não 50px).

### 47 — Elementos Flutuantes

* `float: left/right` “empurra” elementos para o fluxo lateral; útil para layouts antigos, mas hoje **prefira `flex`/`grid`**.
* Em floats, **larguras/alturas** influenciam sobreposição e *wrapping*.

---

## Encadeamento Prático no Projeto

1. **Menu de dificuldade** define `?nivel=...` →
2. App lê `window.location.search` e ajusta **intervalo/velocidade** →
3. A cada *tick*, remove alvo anterior (se houver) →
4. Cria novo alvo com **tamanho** e **lado** aleatórios →
5. Atualiza **cronômetro** e **vidas** no DOM →
6. Finaliza partida limpando `setInterval`.

---

## Referências Rápidas (do próprio código)

```js
// Aleatoriedade normalizada
Math.random()           // 0 → ~1
Math.floor(x)           // arredonda para baixo

// DOM essentials
document.createElement('img')
document.body.appendChild(el)
document.getElementById('id').remove()

// Layout/UX
element.style.position = 'absolute'
element.style.left = posicaoX + 'px'
element.style.top  = posicaoY + 'px'
```

---



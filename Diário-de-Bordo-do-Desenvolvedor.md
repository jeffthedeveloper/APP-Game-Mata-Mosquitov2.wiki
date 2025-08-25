# 📝 Diário de Bordo do Desenvolvedor

> Registro resumido e objetivo dos aprendizados que levaram o **Mata Mosquito v2.0** do protótipo ao padrão-ouro.
> Formato inspirado nas anotações da Udemy: **tempo → título → código → insight**.

**Navegação:**
* 🏠 [[Home]]
* 📖 [[Filosofia de Desenvolvimento e Conceitos do Curso]]
* 📝 Diário (você está aqui)

---

## Lição 232 — Criação e Posicionamento de Elementos Dinâmicos

**⏱️ 5:38**

```js
// Dimensões do palco
var largura = window.innerWidth
var altura  = window.innerHeight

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
mosquito.style.top  = posicaoY + 'px'
mosquito.style.position = 'absolute'

document.body.appendChild(mosquito)
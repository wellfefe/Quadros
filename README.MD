# Galeria de Quadros (Flexbox)

Projeto simples de galeria de imagens usando **HTML + CSS**.  
Os cards (quadros) são organizados com **Flexbox**, com quebra de linha (`flex-wrap`) e ajustes para telas menores via **media query**.

---

## 📸 Preview

Desktop:
![Desktop Preview](./src/images/Desktop.png)

Mobile:
![Mobile Preview](./src/images/Mobile.png)

---
## Links
- Repositório: https://github.com/wellfefe/Quadros
- Live Site: https://wellfefe.github.io/Quadros/
---

## 🚀 Tecnologias usadas

- HTML5
- CSS3
  - Flexbox (`display: flex`, `flex-wrap`, `gap`)
  - Media Queries (responsivo)
- Google Fonts (Public Sans)

---

## 📁 Estrutura de pastas
```
/
├─ index.html
└─ src/
├─ css/
│ ├─ reset.css
│ ├─ style.css
│ └─ responsive.css
└─ images/
├─ rome.png
├─ boat.png
├─ sand-and-sea.png
└─ starry-night.png
```
---

## ✅ Funcionalidades

- Layout em grade usando Flexbox
- Cards com tamanho fixo (`width` e `height`)
- Quebra automática de linha com `flex-wrap: wrap`
- Ajuste de largura e espaçamento em telas menores (media query)

---

## 🧠 Como funciona

### 1) Container Flex (lista)
A lista `.quadros` é um flex container:

- centraliza os itens
- controla espaçamento com `gap`
- quebra os cards para a próxima linha com `flex-wrap`

```css
.quadros{
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}
```
2) Card (quadro)
Cada card tem tamanho fixo:

```css
.quadros .quadro{
  width: 335px;
  height: 431px;
  position: relative;
}
```
3) Texto posicionado dentro do card
Título e artista são posicionados para aparecerem na área inferior do quadro:

```css
.quadros .quadro .title{
  position: relative;
  top: 381px;
  left: 26px;
}
.quadros .quadro .artist{
  position: relative;
  top: 386px;
  left: 26px;
}
```
📱 Responsivo
Em telas até 1440px, o container é limitado para manter uma largura confortável e ajustar o espaçamento:

```css
@media (max-width: 1440px){
  .quadros{
    max-width: 900px;
    margin: 30px 0;
    gap: 0px;
  }
}
```
🛠️ Como rodar o projeto
Baixe ou clone este repositório

Abra o arquivo index.html no navegador

✍️ Autor
GitHub: @wellfefe
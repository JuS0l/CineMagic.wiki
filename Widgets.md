## Container
> Usado para adicionar estilo (cor, borda, padding) ou posicionamento.

**Parâmetros:**
- `width`
- `height`
- `color`
- `padding`
- `margin`
- `alignment`
- `child`

---

## Row
> Organiza os elementos horizontalmente em uma linha.

**Parâmetros:**
- `children`
- `mainAxisAlignment`
- `crossAxisAlignment`

---

## Column
> Organiza os elementos verticalmente em uma coluna.

**Parâmetros:**
- `children`
- `mainAxisAlignment`
- `crossAxisAlignment`

---

## ListView
> Lista de elementos rolável.

**Parâmetros:**
- `children` ou `itemBuilder`
- `scrollDirection`
- `shrinkWrap`
- `padding`

---

## GridView
> Exibe os widgets em forma de grade.

**Parâmetros:**
- `crossAxisCount`
- `children`
- `mainAxisSpacing`
- `crossAxisSpacing`

---

## Image
> Exibe uma imagem (da internet, dos assets ou arquivos locais).

**Parâmetros:**
- `Image.network('url')` ou `Image.asset('path')`
- `width`
- `height`
- `fit`
- `alignment`

---

## Text
> Mostra um texto na tela.

**Parâmetros:**
- `data`
- `style`
- `textAlign`
- `maxLines`
- `overflow`

---

## Button (ElevatedButton)
> Botão clicável com elevação e estilo.

**Parâmetros:**
- `onPressed`
- `child`
- `style`

---

## AppBar
> Barra superior da aplicação com título, ícones e ações.

**Parâmetros:**
- `title`
- `actions`
- `leading`
- `backgroundColor`
- `centerTitle`

---

## SingleChildScrollView
> Permite que um único elemento seja rolável, vertical ou horizontalmente.

**Parâmetros:**
- `child`
- `scrollDirection`
- `padding`

---

## TextField
> Campo de texto interativo para o usuário.

**Parâmetros:**
- `controller`
- `decoration`
- `keyboardType`
- `obscureText`
- `onChanged`

---

## Icon
> Exibe um ícone.

**Parâmetros:**
- `icon`
- `size`
- `color`
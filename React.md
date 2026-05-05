# Introdução a React

*O QUE É?*
biblioteca JS para construir interfaces de usuário;
desenvolvido pelo facebook;
facilita a criação de componentes reutilizáveis;
usa uma abordagem declarativa para criar interfaces.

*PARA OQ SERVE?*

- COMPONENTIZAÇÃO→ facilita a manutenção e reutilização de código
- DESEMPENHO
- COMUNIDADE

```
npm --version
```

*COMANDO PARA INICIAR UM PROJETO:*

```
npm create vite@latest .
```

```
1° abrir um terminal
2° mudar para o git bash
3° comando-
npm run dev
4° comando para recarregar em outro dispositivo-
npm i
5° clicar "Ctrl"+o link
```

### *CRIANDO:*

publics→ imgs e funções para o projeto inteiro

src -> todo o resto (= assets→ imgs e funções (mais otimizada que a publics)
app.css -> estilo do app.jsx
app.jsx -> componente principal
index.css -> estilo de todo o projeto
main.jsx -> renderizar o DOM

components→ pasta para qualquer elemento (todos files devem se iniciar com letra maiúscula | todo componente tem suas propriedades | Os *componentes* são a base do React, permitindo criar elementos de interface de usuário (UI) reutilizáveis e independentes. Eles podem ser definidos como *funções* ou *classes*.)

*Obrigado em todos “.jsx”*

```
import './style.css'

function Header() {
    return (
        
    )
}
export default Header
```
### *React-router-dom:*

biblioteca popular em aplicações React que facilita a navegação entre diferentes páginas ou componentes sem recarregar a página inteira.

comando de criação:
```
npm i react-router-dom:
```
main.jsx

```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'
import { BrowserRouter } from 'react-router-dom'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```
app.jsx
```
<Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
```

# React- useState

*UuseState* mecanismo que permite que o componente funcione e tenha memória e reaja a mudanças

```
const [state, setState] = useState("valorInicial");
```

state -> valor atual

setState -> função que atualiza o valor atual

valorinicial -> estado na primeira renderização
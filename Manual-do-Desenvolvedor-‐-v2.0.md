# 🛠️ Manual do Desenvolvedor - v2.0

Este documento descreve as funcionalidades implementadas e orienta como realizar manutenção no sistema do Pet Shop Patas Felizes.

---

## 📱 Botão de WhatsApp

### Descrição
Implementação de um botão flutuante fixo que permite ao usuário iniciar uma conversa direta via WhatsApp.

### Configuração atual
O botão utiliza a API oficial do WhatsApp com o seguinte padrão de link:

```
https://wa.me/5548999999999
```

### Como funciona
- O número está no formato internacional (DDI + DDD + número)
- O link é inserido no atributo `href` de uma tag `<a>`

### Como alterar o número
1. Localize o botão no HTML:
```
<a href="https://wa.me/5548999999999">
```
2. Substitua pelo novo número no formato:
- Ex: `5599999999999`

### Boas práticas
- Testar o link após alterações  
- Garantir que o número esteja ativo no WhatsApp  

---

## 🖼️ Galeria de Fotos

### Descrição
Seção responsável por exibir imagens dos serviços do pet shop, organizada em formato de grid responsivo com Tailwind CSS.

### Estrutura utilizada
- Layout em grid (`grid`, `grid-cols`)
- Imagens com classes de responsividade

### Como adicionar uma nova imagem
1. Adicione a imagem na pasta:
```
/imagens/
```

2. Copie um modelo existente no HTML:
```
<img src="imagens/exemplo.jpg" class="rounded-lg shadow-md" />
```

3. Substitua pelo nome da nova imagem:
```
<img src="imagens/nova-imagem.jpg" class="rounded-lg shadow-md" />
```

### Boas práticas
- Manter padrão de tamanho  
- Usar imagens leves (otimizadas)  
- Seguir o mesmo estilo visual  

---

## 🎨 Estilos (Cores e Fontes)

### Descrição
O projeto utiliza Tailwind CSS como principal ferramenta de estilização, garantindo padronização e responsividade.

### Cores oficiais
- Principal: `bg-yellow-500`
- Hover: `hover:bg-yellow-600`
- Fundo: `bg-gray-900`
- Texto principal: `text-white`
- Texto secundário: `text-gray-300`

### Fonte
- Padrão do Tailwind (`sans-serif`)

### Diretrizes
- Manter contraste adequado  
- Evitar cores muito claras em fundo claro  
- Seguir padrão visual do projeto  

### Boas práticas
- Reutilizar classes  
- Evitar CSS inline  
- Manter consistência  

---

## ⚙️ Tecnologias Utilizadas
- HTML5  
- Tailwind CSS  
- JavaScript  

---

## 🚀 Recomendações para manutenção futura
- Testar em mobile e desktop  
- Validar formulários  
- Garantir carregamento das imagens  
- Manter consistência visual  

---

## 📌 Versão
Versão atual: **v2.0**
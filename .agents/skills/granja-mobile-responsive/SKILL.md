---
name: granja-mobile-responsive
description: Parametrizar e revisar responsividade da Granja Automática em celulares e tablets, preservando desktop, modo visitante, simulador e telemetria.
---

# Granja Automática — revisão mobile

## Regras
- Leia index.html e os estilos existentes antes de editar. Use a versão oficial como referência e mantenha backup da revisão anterior.
- Isolar ajustes no bloco final de CSS para celulares até 760px e tablets touch de 761 a 1366px (hover:none e pointer:coarse, ou retrato com any-pointer:coarse); preservar telas de desktop com mouse. não alterar desktop, API, armazenamento, contagem, firmware, QR Code ou comportamento visitante.
- Usar os tokens --m-gap, --m-pad, --m-radius, --m-tap e tipografia fluida. Evitar larguras fixas e grid com mínimo automático. Não esconder overflow horizontal para mascarar defeitos.
- Priorizar ovos de hoje, acumulado, temperatura, umidade, aquecimento e conexão. No celular, cartões 2 por linha; contador em largura total. Rótulos longos e números devem quebrar sem cortar. Alvos de toque de 44 px.
- Preservar ilustração da granja, identidade visual, contraste e animação do contador; respeitar prefers-reduced-motion.
- Simulador: sliders em largura total, botão adicionar ovo destacado, falha e reinício separados. Manter controles ocultos no modo real.
- Monitoramento: gráfico em largura total e diagnóstico em linhas que quebrem; não confundir dados indisponíveis com zero.
- Apresentação: slides com altura natural, botões de navegação tocáveis, QR com margem branca intacta, links legíveis e sem corte.
- Modo visitante: nunca exibir ou habilitar fechamento local da produção. Não remover guardas de JavaScript.

## Aceitação
Verificar 320, 360, 375, 390, 414, 430, 600 e 760 px, retrato e paisagem; tablets touch 768, 820, 834, 1024, 1180, 1194 e 1366 px, retrato e paisagem; desktop 1024, 1366, 1920 px. Conferir também modo site para computador e cache do navegador, usando URL de verificação com parâmetro de versão sem mudar o QR Code. Conferir números com 1, 3 e 6 dígitos, texto de falha/offline, visitante e operador, modo real e experimento, seis slides, tela cheia e QR. Testar toque, foco, rolagem e zoom a 200%. Verificar scrollWidth <= clientWidth (exceto navegação horizontal intencional), nenhum elemento cortado, nenhuma sobreposição.
Comparar JavaScript e HTML com a base para alterações só de CSS; confirmar IDs únicos, preservar API GET e backup. Teste visual em navegador real obrigatório para declarar aprovação visual. Se não disponível, informar explicitamente que só houve análise estática.
Publicar apenas com autorização, verificar alias oficial e guardar commit para restauração.
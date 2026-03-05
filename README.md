# Controle de Extintores Veiculares (QR Code Inmetro)

Aplicativo web simples e responsivo para transportadoras controlarem entrega e vencimento de extintores instalados em caminhões.

## Funcionalidades

- Leitura de QR Code pela câmera com `html5-qrcode`.
- Preenchimento automático de:
  - Código QR
  - Número do selo
  - Identificação do extintor
- Formulário de entrega com cálculo automático de vencimento (+12 meses).
- Persistência de dados em `localStorage` (banco local em JSON no navegador).
- Consulta com filtros por placa, QR, data de entrega e data de vencimento.
- Painel de alertas:
  - Extintores vencidos
  - Extintores com vencimento em 30 dias
- Dashboard com indicadores e últimas entregas.
- Exportação de registros para CSV.
- Layout mobile/tablet/desktop.

## Como usar

1. Abra o arquivo `index.html` no navegador (ou rode um servidor local).
2. Clique em **Escanear QR Code** e permita acesso à câmera.
3. Após a leitura, complete os dados de entrega e salve.
4. Use **Consultar registros** para pesquisar.
5. Use **Dashboard** para visualizar indicadores e alertas.
6. Exporte os dados em **Exportar registros CSV**.

## Observações

- Os dados ficam salvos no navegador atual (`localStorage`), sem backend externo.
- Para ambiente corporativo com múltiplos usuários, recomenda-se evoluir para backend com banco centralizado.

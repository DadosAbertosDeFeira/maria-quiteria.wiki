# Câmara Municipal de Feira de Santana

A Câmara Municipal está trabalhando conosco para liberar os dados disponíveis no portal da transparência
através de um _webservice_. O _endpoint_ é `/webservice/`. Para comunicação, devemos enviar uma requisição `POST` com `data` (`aaaa-mm-dd`) e `token`. Exemplo:

```
requests.post(
    'http://<HOST>/webservice/',
    data={'data': '2020-05-05', 'token': 'token-secreto'},
    headers={'User-Agent": "Maria Quitéria'},
).json()
```

Exemplo de _payload_:

```
{
	'inclusoesContrato': [],
	'alteracoesContrato': [],
	'exclusoesContrato': [],
	'inclusoesLicitacao': [],
	'alteracoesLicitacao': [{
		'codLic': '214',
		'codTipoLic': '7',
		'numLic': '004/2020',
		'numTipoLic': '004/2020',
		'objetoLic': 'Contratação de pessoa jurídica do ramo de atividade pertinente para fornecimento, por demanda, de medalhas de condecorações para homenagens prestadas pela Câmara Municipal de Feira de Santana-BA, conforme condições, quantidades e especificações constantes no Edital e seus Anexos.',
		'dtLic': '2020-03-26 09:00:00'
	}],
	'exclusoesLicitacao': [],
	'inclusoesReceita': [],
	'alteracoesReceita': [],
	'exclusoesReceita': [],
	'inclusoesDespesa': [],
	'alteracoesDespesa': [],
	'exclusoesDespesa': []
}
```

### Mensagens de erro

- Método não suportado.
- A data informada é menor do que a data limite.
- Os parâmetros enviados são inválidos.
- Já existe uma requisição em andamento.

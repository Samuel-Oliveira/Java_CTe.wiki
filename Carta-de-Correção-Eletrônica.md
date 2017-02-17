# **Carta De Correção Eletrônica**

Função para Gerar a Carta De Correção Eletrônica:

		try {
			// Inicia As Configurações
			ConfiguracoesIniciaisCte config =  PrincipalTeste.iniciaConfigurações();
			String id = "ID110110" + chave + "01";

			br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento enviEvento = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento();
			enviEvento.setVersao(config.getVersaoCte());

			br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento.InfEvento infoEvento = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento.InfEvento();
			infoEvento.setId(id);
			infoEvento.setCOrgao(config.getEstado().getCodigoIbge());
			infoEvento.setTpAmb(config.getAmbiente());
			infoEvento.setCNPJ(cnpj);
			infoEvento.setChCTe(chave);
			infoEvento.setDhEvento(data);
			infoEvento.setTpEvento("110110");
			infoEvento.setNSeqEvento("1");

			br.inf.portalfiscal.cte.schema_200.evCCeCTe.EvCCeCTe eventoCCe = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.EvCCeCTe();
			eventoCCe.setDescEvento("Carta de Correcao");
			eventoCCe.setXCondUso("A Carta de Correcao e disciplinada pelo Art. 58-B do CONVENIO/SINIEF 06/89: Fica permitida a utilizacao de carta de correcao, para regularizacao de erro ocorrido na emissao de documentos fiscais relativos a prestacao de servico de transporte, desde que o erro nao esteja relacionado com: I - as variaveis que determinam o valor do imposto tais como: base de calculo, aliquota, diferenca de preco, quantidade, valor da prestacao;II - a correcao de dados cadastrais que implique mudanca do emitente, tomador, remetente ou do destinatario;III - a data de emissao ou de saida.");
			
			br.inf.portalfiscal.cte.schema_200.evCCeCTe.EvCCeCTe.InfCorrecao infCorrecao = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.EvCCeCTe.InfCorrecao();
			infCorrecao.setGrupoAlterado("enderReme");
			infCorrecao.setCampoAlterado("nro");
			infCorrecao.setValorAlterado("1234");
			eventoCCe.getInfCorrecao().add(infCorrecao);
			
			br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento.InfEvento.DetEvento detEvento = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.TEvento.InfEvento.DetEvento();
			detEvento.setVersaoEvento(config.getVersaoCte());			
			detEvento.setAny(ObjetoUtil.objectToElement(eventoCCe, br.inf.portalfiscal.cte.schema_200.evCCeCTe.EvCCeCTe.class, "evCCeCTe"));
			
			infoEvento.setDetEvento(detEvento);
			enviEvento.setInfEvento(infoEvento);
			
			br.inf.portalfiscal.cte.schema_200.evCCeCTe.TRetEvento retorno = Cte.cceCte(enviEvento, true);
			System.out.println("Status:" + retorno.getInfEvento().getCStat());
			System.out.println("Motivo:" + retorno.getInfEvento().getXMotivo());
			System.out.println("Data:" + retorno.getInfEvento().getDhRegEvento());

			// Cria TProcEventoCTe
			br.inf.portalfiscal.cte.schema_200.evCCeCTe.TProcEvento procEvento = new br.inf.portalfiscal.cte.schema_200.evCCeCTe.TProcEvento();
			procEvento.setVersao(config.getVersaoCte());
			procEvento.setEventoCTe(enviEvento);
			procEvento.setRetEventoCTe(retorno);

			System.out.println("Xml Final Proc: "+XmlUtil.objectToXml(procEvento));

		} catch (CteException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}
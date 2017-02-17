# **Cancelamento**

Função para Cancelar a CTe:

		try {
			// Inicia As Configurações
//			ConfiguracoesIniciaisCte config =  PrincipalTeste.iniciaConfigurações();

			String id = "ID110111" + chave + "01";

			br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento enviEvento = new br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento();
			enviEvento.setVersao(config.getVersaoCte());

			br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento.InfEvento infoEvento = new br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento.InfEvento();
			infoEvento.setId(id);
			infoEvento.setCOrgao(config.getEstado().getCodigoIbge());
			infoEvento.setTpAmb(config.getAmbiente());
			infoEvento.setCNPJ(cnpj);
			infoEvento.setChCTe(chave);
			infoEvento.setDhEvento(data);
			infoEvento.setTpEvento("110111");
			infoEvento.setNSeqEvento("1");

			br.inf.portalfiscal.cte.schema_200.evCancCTe.EvCancCTe eventoCancela = new br.inf.portalfiscal.cte.schema_200.evCancCTe.EvCancCTe();
			eventoCancela.setDescEvento("Cancelamento");
			eventoCancela.setNProt(protocolo);
			eventoCancela.setXJust("Teste de Cancelmento");
			
			br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento.InfEvento.DetEvento detEvento = new br.inf.portalfiscal.cte.schema_200.evCancCTe.TEvento.InfEvento.DetEvento();
			detEvento.setVersaoEvento(config.getVersaoCte());			
			detEvento.setAny(ObjetoUtil.objectToElement(eventoCancela, br.inf.portalfiscal.cte.schema_200.evCancCTe.EvCancCTe.class, "evCancCTe"));
			
			infoEvento.setDetEvento(detEvento);
			enviEvento.setInfEvento(infoEvento);
			
			br.inf.portalfiscal.cte.schema_200.evCancCTe.TRetEvento retorno = Cte.cancelarCte(enviEvento, true);
			System.out.println("Status:" + retorno.getInfEvento().getCStat());
			System.out.println("Motivo:" + retorno.getInfEvento().getXMotivo());
			System.out.println("Data:" + retorno.getInfEvento().getDhRegEvento());

			// Cria TProcEventoCTe
			br.inf.portalfiscal.cte.schema_200.evCancCTe.TProcEvento procEvento = new br.inf.portalfiscal.cte.schema_200.evCancCTe.TProcEvento();
			procEvento.setVersao(config.getVersaoCte());
			procEvento.setEventoCTe(enviEvento);
			procEvento.setRetEventoCTe(retorno);

			System.out.println("Xml Final Proc: "+XmlUtil.objectToXml(procEvento));

		} catch (CteException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}
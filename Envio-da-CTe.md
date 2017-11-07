Exemplo de Como Ficaria o Envio da CT-e.

    import br.com.samuelweb.certificado.exception.CertificadoException;
    import br.com.samuelweb.cte.Cte;
    import br.com.samuelweb.cte.dom.ConfiguracoesIniciais;
    import br.com.samuelweb.cte.dom.StatusEnum;
    import br.com.samuelweb.cte.exception.CteException;
    import br.com.samuelweb.cte.util.ObjetoUtil;
    import br.com.samuelweb.cte.util.XmlUtil;
    import br.inf.portalfiscal.cte.schema_300.cteModalRodoviario.Rodo;
    import br.inf.portalfiscal.cte.schema_300.enviCTe.TEnviCTe;
    import br.inf.portalfiscal.cte.schema_300.retEnviCTe.TRetEnviCTe;
    import javax.xml.bind.JAXBException;
    import java.time.LocalDateTime;

    /**
     * @author Samuel Oliveira
     */
    public class EnvioCte {

    public static void main(String[] args) {

        try {
            //Veja https://github.com/Samuel-Oliveira/Java_CTe/wiki/Configura%C3%A7%C3%B5es-CTe
            ConfiguracoesIniciais config = ConfigTeste.iniciaConfiguracoes();

            String numero = "105"; //TODO Preencha o NUmero
            String numeroChave = "000000" + numero;
            String cct = "00000" + numero;
            String cnpj = "18521886000184"; //TODO Preencha o Cnpj

            // Inicia As Configurações

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe cte = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe();
            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte infCTe = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte();

            // Substitua X Pela Chave
            String chave = "521711" + cnpj + "57001" + numeroChave + "1" + cct; //TODO Preencha a Chave
            String chaveCompl = chave + XmlUtil.modulo11(chave);

            infCTe.setId("CTe" + chaveCompl);
            infCTe.setVersao(config.getVersao());

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Ide ide = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Ide();
            ide.setCUF(config.getEstado().getCodigoIbge());
            ide.setCCT(cct);
            ide.setCFOP("5351");
            ide.setNatOp("TRANSPORTE INTERNO");
            ide.setMod("57");
            ide.setSerie("1");
            ide.setNCT(numero);
            ide.setDhEmi(XmlUtil.dataCte(LocalDateTime.now()));
            ide.setTpImp("1");
            ide.setTpEmis("1");
            ide.setCDV("" + XmlUtil.modulo11(chave));
            ide.setTpAmb(config.getAmbiente());
            ide.setTpCTe("0");
            ide.setProcEmi("0");
            ide.setVerProc("1.0");
            ide.setCMunEnv("5219753");
            ide.setXMunEnv("Anapolis");
            ide.setUFEnv(br.inf.portalfiscal.cte.schema_300.enviCTe.TUf.valueOf("GO"));
            ide.setModal("01");
            ide.setTpServ("0");
            ide.setCMunIni("5219753");
            ide.setXMunIni("Anapolis");
            ide.setUFIni(br.inf.portalfiscal.cte.schema_300.enviCTe.TUf.valueOf("GO"));
            ide.setCMunFim("5219753");
            ide.setXMunFim("Anapolis");
            ide.setUFFim(br.inf.portalfiscal.cte.schema_300.enviCTe.TUf.valueOf("GO"));
            ide.setRetira("1");
            ide.setIndIEToma("1");

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Ide.Toma3 toma3 = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Ide.Toma3();
            toma3.setToma("3");
            ide.setToma3(toma3);
            infCTe.setIde(ide);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Compl compl = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Compl();
            compl.setXObs("FORMA DE PAGAMENTO DEPOSITO BANCARIO,FAVOR ENVIAR COPIA DO COMPROVANTE PARA O TRANSPORTADOR E ANEXAR VIA A DA CONTABILIDADE");
            infCTe.setCompl(compl);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Emit emit = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Emit();
            emit.setCNPJ(cnpj);
            emit.setIE("105790257");
            emit.setXNome("TRC TRANSPORTES LTDA");
            emit.setXFant("TRC TRANSPORTES LTDA");

            br.inf.portalfiscal.cte.schema_300.enviCTe.TEndeEmi enderEmit = new br.inf.portalfiscal.cte.schema_300.enviCTe.TEndeEmi();
            enderEmit.setXLgr("AV SANTO ANTONIO & CIA");
            enderEmit.setNro("0");
            enderEmit.setXCpl("QD 17 LT 01-02-03");
            enderEmit.setXBairro("PQ STO ANTONIO");
            enderEmit.setCMun("5219753");
            enderEmit.setXMun("SANTO ANTONIO DO DESCOBERTO");
            enderEmit.setUF(br.inf.portalfiscal.cte.schema_300.enviCTe.TUFSemEX.valueOf("GO"));
            enderEmit.setCEP("72900000");
            enderEmit.setFone("6233215175");

            emit.setEnderEmit(enderEmit);
            infCTe.setEmit(emit);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Rem rem = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Rem();
            rem.setCNPJ("01241994000605");
            rem.setIE("103255788");
            rem.setXNome("CT-E EMITIDO EM AMBIENTE DE HOMOLOGACAO - SEM VALOR FISCAL");
            rem.setEmail("samuel@autocomsistemas.com.br");

            br.inf.portalfiscal.cte.schema_300.enviCTe.TEndereco enderRem = new br.inf.portalfiscal.cte.schema_300.enviCTe.TEndereco();
            enderRem.setXLgr("Rua: Teste");
            enderRem.setNro("0");
            enderRem.setXBairro("TESTE");
            enderRem.setCMun("5219753");
            enderRem.setXMun("SANTO ANTONIO DO DESCOBERTO");
            enderRem.setUF(br.inf.portalfiscal.cte.schema_300.enviCTe.TUf.GO);
            enderRem.setCEP("75120683");
            enderRem.setCPais("1058");
            enderRem.setXPais("Brasil");
            rem.setEnderReme(enderRem);
            infCTe.setRem(rem);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Dest dest = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Dest();
            dest.setCNPJ("07826959000120");
            dest.setIE("104024585");
            dest.setXNome("CT-E EMITIDO EM AMBIENTE DE HOMOLOGACAO - SEM VALOR FISCAL");
            dest.setEmail("samuel@autocomsistemas.com.br");

            br.inf.portalfiscal.cte.schema_300.enviCTe.TEndereco enderDest = new br.inf.portalfiscal.cte.schema_300.enviCTe.TEndereco();
            enderDest.setXLgr("Rua: Teste");
            enderDest.setNro("0");
            enderDest.setXBairro("TESTE");
            enderDest.setCMun("5219753");
            enderDest.setXMun("SANTO ANTONIO DO DESCOBERTO");
            enderDest.setUF(br.inf.portalfiscal.cte.schema_300.enviCTe.TUf.GO);
            enderDest.setCEP("75120683");
            enderDest.setCPais("1058");
            enderDest.setXPais("Brasil");
            dest.setEnderDest(enderDest);
            infCTe.setDest(dest);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.VPrest prest = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.VPrest();
            prest.setVTPrest("410.00");
            prest.setVRec("410.00");
            infCTe.setVPrest(prest);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Imp imp = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.Imp();

            br.inf.portalfiscal.cte.schema_300.enviCTe.TImp icms = new br.inf.portalfiscal.cte.schema_300.enviCTe.TImp();

            br.inf.portalfiscal.cte.schema_300.enviCTe.TImp.ICMS45 icms45 = new br.inf.portalfiscal.cte.schema_300.enviCTe.TImp.ICMS45();
            icms45.setCST("40");
            icms.setICMS45(icms45);

            imp.setICMS(icms);
            infCTe.setImp(imp);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm infCTeNorm = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm();

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfCarga infCarga = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfCarga();
            infCarga.setVCarga("29100.00");
            infCarga.setProPred("OLEO DIESEL");

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfCarga.InfQ infQ = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfCarga.InfQ();
            infQ.setCUnid("04");
            infQ.setTpMed("LT");
            infQ.setQCarga("10000.0000");
            infCarga.getInfQ().add(infQ);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfDoc infDoc = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfDoc();

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfDoc.InfNFe infNFe = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfDoc.InfNFe();
            infNFe.setChave("52170101241994000605550030002868271002045403");
            infDoc.getInfNFe().add(infNFe);

            br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfModal infModal = new br.inf.portalfiscal.cte.schema_300.enviCTe.TCTe.InfCte.InfCTeNorm.InfModal();
            infModal.setVersaoModal(config.getVersao());

            br.inf.portalfiscal.cte.schema_300.cteModalRodoviario.Rodo rodo = new br.inf.portalfiscal.cte.schema_300.cteModalRodoviario.Rodo();
            rodo.setRNTRC("47008950");

            infModal.setAny(ObjetoUtil.objectToElement(rodo, Rodo.class, "rodo"));

            infCTeNorm.setInfCarga(infCarga);
            infCTeNorm.setInfDoc(infDoc);
            infCTeNorm.setInfModal(infModal);

            infCTe.setInfCTeNorm(infCTeNorm);

            // Monta EnviCte
            TEnviCTe enviCTe = new TEnviCTe();
            enviCTe.setVersao(config.getVersao());
            enviCTe.setIdLote("1");

            cte.setInfCte(infCTe);
            enviCTe.getCTe().add(cte);

            // MOnta e Assina o XML
            enviCTe = Cte.montaCte(enviCTe, true);

            // Envia a Cte para a Sefaz
            TRetEnviCTe retorno = Cte.enviarCte(enviCTe);
            if (!retorno.getCStat().equals(StatusEnum.LOTE_RECEBIDO.getCode())) {
                throw new CteException("Status:" + retorno.getCStat() + " - Motivo:" + retorno.getXMotivo());
            }

            String recibo = retorno.getInfRec().getNRec();

            br.inf.portalfiscal.cte.schema_300.retConsReciCTe.TRetConsReciCTe retornoCte;
            while (true) {
                retornoCte = Cte.consultaRecibo(recibo);
                if (retornoCte.getCStat().equals("105")) {
                    System.out.println("Lote Em Processamento, vai tentar novamente apos 2 Segundo.");
                    Thread.sleep(2000);
                } else {
                    break;
                }
            }

            if (!retornoCte.getCStat().equals(StatusEnum.LOTE_PROCESSADO.getCode())) {
                throw new CteException("Status:" + retornoCte.getCStat() + " - " + retornoCte.getXMotivo());
            }

            System.out.println("Status: " + retornoCte.getProtCTe().get(0).getInfProt().getCStat() + " - " + retornoCte.getProtCTe().get(0).getInfProt().getXMotivo());
            System.out.println("Data: " + retornoCte.getProtCTe().get(0).getInfProt().getDhRecbto());

            if (retornoCte.getProtCTe().get(0).getInfProt().getCStat().equals(StatusEnum.AUTORIZADO.getCode())) {
                System.out.println("Protocolo: " + retornoCte.getProtCTe().get(0).getInfProt().getNProt());
                System.out.println("XML Final: " + XmlUtil.criaCteProc(enviCTe, retornoCte.getProtCTe().get(0)));
            }

        } catch (CteException | JAXBException | InterruptedException | CertificadoException e) {
            System.out.println("Erro:" + e.getMessage());
        }

    }
    }
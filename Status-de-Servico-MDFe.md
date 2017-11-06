# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz:

    import br.com.samuelweb.certificado.exception.CertificadoException;
    import br.com.samuelweb.cte.dom.ConfiguracoesIniciais;
    import br.com.samuelweb.cte.exception.EmissorException;
    import br.com.samuelweb.mdfe.Mdfe;
    import br.inf.portalfiscal.mdfe.schema_300.retConsStatServMDFe.TRetConsStatServ;
    import cte.ConfigTeste;

    /**
     * @author Samuel Oliveira
     */
    public class StatusServico {

    public static void main(String[] args) {
        try {

            //Veja https://github.com/Samuel-Oliveira/Java_CTe/wiki/Configura%C3%A7%C3%B5es-CTe
            ConfiguracoesIniciais config = ConfigTeste.iniciaConfiguracoes();

            TRetConsStatServ retorno = Mdfe.statusServico();

            System.out.println("Status:" + retorno.getCStat());
            System.out.println("Motivo:" + retorno.getXMotivo());
            System.out.println("Data:" + retorno.getDhRecbto());

        } catch (EmissorException | CertificadoException e) {
            System.out.println("Erro:" + e.getMessage());
        }
    }
    }
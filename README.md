# DC-Picker
Picker do DC para acabar com a Janja Maldita

https://www.vpnbook.com/pt/freevpn/wireguard-vpn

US server
443:HTTPS
concorda e baixa o arquivo conf e coloca dentro da pasta do programa que voce baixou, voce vai selecionar o arquivo na pagina do lado direito, para achar o executavel do discord ele vai ta numa pasta
C:\Users\user\AppData\Local\Discord\app-1.0.9253
ai vc seleciona o executavel com o discord fechado e abre com o aplicativo, assim ele inicia em outro server assim que vc perceber qe vc ta com o ping um pouco alto, vc ja consegue transmitir a tela pq vai ter dado certo

# 🚀 DCPicker Split Tunnel (Versão Portátil)

Ferramenta avançada de *Split Tunneling* para Windows baseada em **WireGuard** e **WireSock**, permitindo isolar aplicativos específicos (como o Discord) diretamente na VPN sem afetar o restante da rede do computador.

---

## 📁 O que deve conter na pasta do programa?

Para que o programa funcione corretamente na máquina do usuário final, a pasta deve conter **exatamente** esta estrutura:

```text
📂 SuaPastaDoPrograma/
 ┣ 📜 DCPicker.SplitTunnel.Gui.exe  (O executável principal)
 ┣ 📂 sdk/                          (Pasta contendo o binário do WireSock)
 ┃  ┗ 📜 wiresock-client.exe
 ┗ 📜 wireguard_trabalho.conf       (O SEU arquivo de configuração da VPN)

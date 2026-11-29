# Redes e PKI

AdGuard Home fornece DNS interno; Nginx Proxy Manager encaminha serviços HTTPS; Smallstep CA emite certificados privados. A renovação automatizada utiliza ACME e systemd. Ansible distribui a confiança na CA para Linux e Windows, com configuração adicional para aplicações em containers quando necessário. A confiança TLS foi validada. Nomes DNS reais, certificados e chaves não são publicados.

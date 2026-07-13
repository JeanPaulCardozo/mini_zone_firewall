\# Mini Zone-Based Firewall



Proyecto de aprendizaje para construir y probar un firewall básico con `nftables` dentro de un laboratorio Docker aislado.



\## Objetivo



Controlar el tráfico entre un cliente de laboratorio y un servidor protegido mediante reglas explícitas de firewall.



\## Funcionalidades previstas



\- Bloquear tráfico por defecto.

\- Permitir conexiones ya establecidas.

\- Permitir SSH solo desde una IP autorizada del laboratorio.

\- Permitir o bloquear puertos específicos.

\- Registrar intentos de conexión bloqueados.

\- Probar cada regla de forma controlada.



\## Alcance y seguridad



Este proyecto se ejecutará únicamente en contenedores Docker locales y redes autorizadas de laboratorio. No se aplicarán reglas al equipo Windows anfitrión ni se probarán sistemas externos.



\## Arquitectura prevista



Cliente de laboratorio → Firewall → Servidor protegido


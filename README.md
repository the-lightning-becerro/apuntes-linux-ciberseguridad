# apuntes-linux-ciberseguridad

## ¿Qué es este repositorio?
Este es un cuaderno de notas donde explicare con mis propias palabras qué es lo que hacen algunos comandos de Linux y además documentar mis avances en el aprendizaje de la terminal de linux. 

## ¿Qué objetivo quiero lograr con este repositorio?
Quiero lograr conseguir una base sólida en línea de comandos, redes y seguridad defensiva (Blue team / SOC) mediante laboratorios virtuales y retos prácticos.

## Temas que quiero cubrir:
- [ ] **Navegación y manejo de archivos:** `ls`, `cd`, `cp`, `mv`, `rm`
- [ ] **Lectura y filtrado de logs:** `cat`, `less`, `head`, `tail -f`, `grep`, pipes (`|`)
- [ ] **Auditoría básica:** Revisión de `/var/log/auth.log` y uso de `sudo`
- [ ] **Redirección y búsqueda:** `>`, `>>`, `wc -l`, `find`
- [ ] **Usuarios y permisos:** `chmod`, `chown`, `id`, `whoami`
- [ ] **Procesos y servicios:** `ps`, `top`, `kill`, `systemctl`
- [ ] **Redes en Linux:** `ip a`, `ping`, `ss`, `curl`

## Práctica externa
- **Overthewire: Bandit** *(en progreso - no voy a poner contraseñas, solo la metodologia y razonamiento que use para resolver los diversos problemas que se presentaron)*
- Laboratorios locales en máquinas virtuales (Ubuntu en VirtualBox).

## Estructura del repositorio
- `01-navegacion.md` — Comandos básicos para moverse en la terminal
- `02-logs-y-filtros.md` — Lectura y análisis de registros con `grep`, `tail` y pipes
- `03-auditoria-basica.md` — Revisión y registro en tiempo real del sistema con `/var/log/auth.log` y uso de usuario root
- `04-redireccion-y-busqueda.md` — Como redirigir la información a otros archivos y contar el número de líneas
- `05-usuarios-y-permisos.md` — Gestionar permisos entre usuarios
- `06-procesos-y-servicios.md` — Monitorear, controlar procesos en ejecución y administrar los servicios del sistema en Linux
- `07-redes-en-linux.md` — Comandos básicos de redes para comprobar conectividades y puertos
- `overthewire-bandit.md` — Bitácora de resolución de niveles

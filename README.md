# apuntes-linux-ciberseguridad

## ¿Qué es este repositorio?
Este es un cuaderno de notas donde explicare con mis propias palabras qué es lo que hacen algunos comandos de Linux y además documentar mis avances en el aprendizaje de la terminal de linux. 

## ¿Qué objetivo quiero lograr con este repositorio?
Quiero lograr conseguir una base sólida en línea de comandos, redes y seguridad defensiva (Blue team / SOC) mediante laboratorios virtuales y retos prácticos.

## Temas que quiero cubrir:
- [x] **Navegación y manejo de archivos:** `ls`, `cd`, `cp`, `mv`, `rm`
- [x] **Lectura y filtrado de logs:** `cat`, `less`, `head`, `tail -f`, `grep`, pipes (`|`)
- [x] **Auditoría básica:** Revisión de `/var/log/auth.log` y uso de `sudo`
- [ ] **Redirección y búsqueda:** `>`, `>>`, `wc -l`, `find`
- [ ] **Usuarios y permisos:** `chmod`, `chown`, `id`, `whoami`
- [ ] **Procesos y servicios:** `ps`, `top`, `kill`, `systemctl`
- [ ] **Redes en Linux:** `ip a`, `ping`, `ss`, `curl`

## Práctica externa
- **Overthewire: Bandit** *(en progreso - no voy a poner contraseñas, solo la metodologia y razonamiento que use para resolver los diversos problemas que se presentaron)*
- Laboratorios locales en máquinas virtuales (Ubuntu en virtualbox).

## Estructura del repositorio
- `01-navegacion.md` — Comandos básicos para moverse en la terminal
- `02-logs-y-filtros.md` — Lectura y análisis de registros con `grep`, `tail` y pipes
- `overthewire-bandit.md` — Bitácora de resolución de niveles

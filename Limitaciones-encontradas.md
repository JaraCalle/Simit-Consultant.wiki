El tiempo de carga de la API se ve muy afectado directamente por el rendimiento de la API del SIMIT, por lo cual existe una limitante externa a nosotros cómo desarrolladores en la velocidad de respuesta que podemos ofrecer al realizar las consultas.

Por mi parte, intenté solventar esto un poco usando concurrencia, para las consultas masivas. Intentando así reducir al maximo el tiempo de carga
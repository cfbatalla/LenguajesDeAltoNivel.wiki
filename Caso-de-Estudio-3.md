[Principal](Home)=>[Casos de Estudio](Casos-de-Estudio)==> [Caso de Estudio 3](https://github.com/cfbatalla/LenguajesDeAltoNivel/wiki/Caso-de-Estudio-3)
### CobraFacilYa

<p>En el siguiente caso de uso se presenta un ejemplo poporcionado por el profesor de la asignatura, en el cual </p>
>  create table tbempresa 
(
  idemp                d_identificador ,
  nombre                      d_text80 ,
  alias                       d_text12 ,
  direccion                  d_text300 ,
  telefono1                  d_nro_tlf ,
  telefono2                  d_nro_tlf ,
  email                        d_email ,
  contacto                    d_text80 ,
  observaciones              d_text300 ,
  nrocuenta                   d_text12 ,
  tipocuenta          d_emp_tipocuenta ,
  tipodescarga      d_emp_tipodescarga ,
  ci_rif                      d_ci_rif ,
  "password"                  d_text20 ,
  passwordconfirm             d_text20 ,
 constraint pk_tbempresa primary key (idemp)
); `
[[Home]]

La instal·lació de ROLSAC fonamentalment es pot realitzar de tres formes diferents:

* A partir d'una Màquina Virtual
* A partir d'un Binari (.ear)
* Compilant el codi font


Màquina Virtual
===============

<table border=0>
<tr>
<td>
En aquest cas, ja és una instal·lació completa de ROLSAC realitzada en una <a href="http://ca.wikipedia.org/wiki/M%C3%A0quina_virtual">Màquina Virtual</a> . Aquest sistema ofereix un Sistema Operatiu Linux (distribució SLAX), amb un entorn ja preconfigurat de desenvolupament (eines com java i ant) i producció (PostgreSQL i JBOSS).<br>
Podeu trobar aquestes màquines virtual en la <a href="http://sourceforge.net/projects/rolsac/files/">zona de descarrègues de Rolsac</a> en la següent ruta /rolsac-x.y/rolsac-x.y.z/vmware/slax/.  Es molt recomanable llegir el document readme_ca.txt que trobareu en aquest directori ja que aquí s'explica com posar en marxa la màquina virtual.
</td>
<td>
<a href="https://raw.githubusercontent.com/GovernIB/rolsac/binaris/wiki_Attachments/Instal%C2%B7laci%C3%B3/attachment/ScreenShot_Maquina_Virtual.png" target="_blank">
<img src="https://raw.githubusercontent.com/GovernIB/rolsac/binaris/wiki_Attachments/Instal%C2%B7laci%C3%B3/attachment/ScreenShot_Maquina_Virtual_Thumb.png"/>
</a>
</td>
</tr>
</table>


Binari EAR
==========
Si tenim una màquina preconfigurada amb una instal.lació de Java, JBoss i una base de dades (PostgreSQL o Oracle) llavors només hem de descarregar-nos el fitxer que encapsula tota l'aplicació ROLSAC (fitxer ear) i els fitxers de configuració. <br>
Podeu trobar aquests fitxers en la [zona de binaris de Rolsac](hhttps://github.com/GovernIB/rolsac/tree/binaris) en la següent ruta /rolsac-x.y/rolsac-x.y.z/bin/ dins d'un zip o dins la [zona de Releases](https://github.com/GovernIB/rolsac/releases).<br>
Per posar-ho tot en marxa s'han de seguir les instruccions que es descriuen dins del document "Guia_Rapida_de_Instalacio_de_Rolsac.pdf" que es pot trobar dins del mateix directori 'bin' o dins del subversion accedint a aquest enllaç: [Guia_Rapida_de_Instalacio_de_Rolsac](http://rolsac.svn.sourceforge.net/viewvc/rolsac/rolsac-core/branches/rolsac-1.1/doc/pdf/Guia_Rapida_de_Instalacio_de_Rolsac.pdf).


Compilació
==========
Aquesta forma és la que seguirem si volem desenvolupar sobre el producte o fer proves de modificació del codi font. El sistema haurà d'estar configurat amb algun [JDK de java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (no JRE) i amb [ant](http://ant.apache.org/).<br>
Per compilar s'han de seguir les instruccions que es detallen en l''''Annex''' del document "Guia_Rapida_de_Instalacio_de_Rolsac.pdf" que es pot trobar accedint a aquest enllaç: [Guia_Rapida_de_Instalacio_de_Rolsac](http://rolsac.svn.sourceforge.net/viewvc/rolsac/rolsac-core/branches/rolsac-1.1/doc/pdf/Guia_Rapida_de_Instalacio_de_Rolsac.pdf)
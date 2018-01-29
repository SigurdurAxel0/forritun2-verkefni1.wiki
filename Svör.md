1. Ubuntu Server er miðlara stýrikerfi, þróað af Canonical og opinn source programmers um allan heim, sem vinnur með næstum hvaða vélbúnaði eða virtualization platform. Það getur þjónað upp vefsíðum, skráarhlutum og gámum, auk þess að auka tilboð þitt með ótrúlegum cloud presence.
2. Apache vísar til 'Apache HTTP miðlara'. Það er open source, vefur framreiðslumaður umsókn hannað fyrir nútíma stýrikerfi eins og Microsoft Windows, Netware, o.fl. Nginx er ókeypis, opinn uppspretta HTTP og öfugri proxy-miðlara. Ólíkt Apache, það er léttur miðlara. Bæði eru ólík í mörgum öðrum þáttum líka.
3.
CGI
Í tölvuforriti, Common Gateway Interface býður upp á staðlaða samskiptareglur fyrir vefþjónum til að framkvæma
forrit sem framkvæmur eins og hugbúnaðarforrit sem keyra á netþjóni sem býr til vefsíðum með virkum hætti.
mod_python
Mod_python er Apache server sem byggir á Python túlkunni innan
serverinum og veitir tengi til Apache server innri sem og grunn ramma fyrir einfalda umsókn
þróun í þessu umhverfi. Kostir eru fjölhæfni og hraði.
FastCgi and SCGI
FastCGI leyfir tæknilega tvíhliða multiplexing, en SCGI er ekki einu sinni einhliða eingöngu multiplexing.
SCGI er í lagi fyrir örlítið vefsvæði með litla umferð þar sem hverja beiðni er meðhöndluð að fullu einu sinni í einu.
mod_wsgi
mod_wsgi er Apache HTTP Server mát af Graham Dumpleton sem veitir WSGI samhæft viðmót
fyrir hýsingu Python undirstaða vefur umsókn undir Apache. Frá útgáfu 4.5.3 styður mod_wsgi Python 2 og 3
Gunicorn
Gunicorn "Green Unicorn" er Python Web Server Gateway Interface (WSGI) HTTP server.
Það er pre-fork worker model, afhent frá Ruby's Unicorn project. The Gunicorn miðlara er í stórum dráttum samhæft við fjölda ramma á vefnum,
einfaldlega hrint í framkvæmd, ljétt á auðlindum miðlara og tiltölulega hratt.
uWSGI
uWSGI er hugbúnað sem "stefnir að því að þróa fullt stafla til að byggja upp hýsingarþjónustu".
Það er nefnt eftir Web Server Gateway Interface (WSGI), sem var fyrsta viðbótin sem studd var af verkefninu.
6.HTTP 2.0 er tvöfaldur siðareglur sem multiplexes fjölmargir lækir fara yfir einn (venjulega TLS-dulkóðuð) TCP tengingu.
Innihald hvers straums er HTTP 1.1 beiðnir og svör, bara kóðuð og pakkað upp á annan hátt. HTTP2 bætir við fjölda aðgerða til að stjórna straumunum, en skilur gömlu merkingarfræði ósnortið.

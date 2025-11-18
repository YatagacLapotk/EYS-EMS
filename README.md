# EYS/EMS 

Bu proje Teknofest Efficiency Challange kapsamında düzenlenen Hidromobil kategorisinde ben ve arkadaşım Murat ile birlikte tasarlamış olduğumuz **EYS(Enerji Yönetim Sistemi)'dir.**

EYS1.0 sistemimiz Hidrojen yakıtından gelen 48V ve bataryadan gelen 72V gerilimlerin akımları ayaranabilir olacak şekilde bir 72V çıkış gerilimi vermektedir. Bu sistemimizde 3 tane buck converter ve 1 tande de boost converter kullanılmıştır.

* Buck Converter'lar: 

1. 72V/24V@6A
2. 72V/12V@3A
3. 24V/5V@3A

* Boost Converter:

1. 48V/72V@7A

Bu sistemimizi gerçeğe dönüştürmüş olsak da yaptığımız bir çok hata dolayısıyla çalışmamıştır.
Bunun için bir sistem daha hazırladık. Bu da EYS2.0 sistemimizdir.

Bu sistemimizde ise öncekinden farklı olarak sadece 2 tane boost converter kullanılmıştır. Çünkü akım yükü iki converter'a dağıtılarak sistemin verimi arttırılmaya çalışılmıştır. Burada iki converter'ımız da hidrojen yakıtından gelen 48V gerilimi 72V gerilime çevirmiştir. Akım kontrolü hala vardır. 

Boost converter: **2x 48V/72@15A** 

Bu sistemimiz ise PCB tasarımında çıkan hatalardan dolayı üretilememiştir. 


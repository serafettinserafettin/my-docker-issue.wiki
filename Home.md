**Docker tips&tricks**	


* docker	
* docker --version	
* docker-compose --version	
* docker-machine --version	
* docker	
* docker COMMAND --help	
* docker --help	
* docker ps	
* docker ps -a 	
* docker info	
* docker version	
* docker run hello-world	to test pulling an image from Docker Hub and starting a container.
* docker run -it ubuntu bash	This will download the ubuntu container image and start it.
* docker run -d -p 80:80 --name webserver nginx	This will download the nginx container image and start it
* docker pull hello-world	
* docker images	
* docker run it ubuntu bash	
* docker stop webserver(container name)	
* docker start webserver(container name)	
* docker inspect <container_id>	detail about conatiner
* docker start -a e139e975009f	attach to terminal
* docker start e139e975009f	
* docker logs <container_id>	in order to display detached mode container outputs
* docker rm <container_id>	remove container (if it stopped)
* docker rm -f <container_id>	
* docker stop <container_id>	
* docker rmi <container_id>	To remove an image you no longer need, use docker rmi followed by an image ID or image name
* docker run -p 8085:80 nginx 	http://localhost:8085/
* docker run -d -p 80:80 --name webserver nginx	http://localhost
* docker exec -it <container_id> /bin/bash	docker exec -it b9 /bin/bash
* docker attach  <container_id>	
* docker tag a748835505b2 serafettin/myapp:0.1	
	The container is not a real full functional OS.(?) When you run a container the process you launch take the PID 1 and assume init power. So when that process is terminated the daemon stop the container until a new process is launched (via docker start) (More explanation on the matter http://phusion.github.io/baseimage-docker/#intro)
* docker run -d foo	If you want a container that run in detached mode
* docker kill <container_id>	
* docker run --rm -v c:/Users:/data alpine ls /data	use windows driver available to containers
* docker images	Lokal registery’de mevcut bulunan Image’ları listeler
* docker ps	Halihazırda çalışmakta olan Container’ları listeler
* docker ps -a	Docker Daemon üzerindeki bütün Container’ları listeler
* docker ps -aq	Docker Daemon üzerindeki bütün Container’ların ID’lerini listeler
* docker pull <repository_name>/<image_name>:<image_tag>	Belirtilen Image’ı lokal registry’ye indirir. Örnek: docker pull gsengun/jmeter3.0:1.7
* docker top <container_id>	İlgili Container’da top komutunu çalıştırarak çıktısını gösterir
* docker run -it <image_id|image_name> CMD	Verilen Image’dan terminal’i attach ederek bir Container oluşturur
* docker pause <container_id>	İlgili Container’ı duraklatır
* docker unpause <container_id>	İlgili Container pause ile duraklatılmış ise çalışmasına devam ettirilir
* docker stop <container_id>	İlgili Container’ı durdurur
* docker start <container_id>	İlgili Container’ı durdurulmuşsa tekrar başlatır
* docker rm <container_id>	İlgili Container’ı kaldırır fakat ilişkili Volume’lara dokunmaz
* docker rm -v <container_id>	İlgili Container’ı ilişkili Volume’lar ile birlikte kaldırır
* docker rm -f <container_id>	İlgili Container’ı zorlayarak kaldırır. Çalışan bir Container ancak -f ile kaldırılabilir
* docker rmi <image_id|image_name>	İlgili Image’ı siler
* docker rmi -f <image_id|image_name>	İlgili Image’ı zorlayarak kaldırır, başka isimlerle Tag’lenmiş Image’lar -f ile kaldırılabilir
* docker info	Docker Daemon’la ilgili özet bilgiler verir
* docker inspect <container_id>	İlgili Container’la ilgili detaylı bilgiler verir
* docker inspect <image_id|image_name>	İlgili Image’la ilgili detaylı bilgiler verir
* docker rm $(docker ps -aq)	Bütün Container’ları kaldırır
* docker stop $(docker ps -aq)	Çalışan bütün Container’ları kaldırır
* docker rmi $(docker images -aq)	Bütün Image’ları kaldırır
* docker images -q -f dangling=true	Dangling (taglenmemiş ve bir Container ile ilişkilendirilmemiş) Image’ları listeler
* docker rmi $(docker images -q -f dangling=true)	Dangling Image’ları kaldırır
* docker volume ls -f dangling=true	Dangling Volume’ları listeler
* docker volume rm $(docker volume ls -f dangling=true -q)	Danling Volume’ları kaldırır
* docker logs <container_id>	İlgili Container’ın terminalinde o ana kadar oluşan çıktıyı gösterir
* docker logs -f <container_id>	İlgili Container’ın terminalinde o ana kadar oluşan çıktıyı gösterir ve -f follow parametresi ile o andan sonra oluşan logları da göstermeye devam eder
* docker exec <container_id> <command>	Çalışan bir Container içinde bir komut koşturmak için kullanılır
* docker exec -it <container_id> /bin/bash	Çalışan bir Container içinde terminal açmak için kullanılır. İlgili Image’da /bin/bash bulunduğu varsayımı ile
* docker attach <container_id>	Önceden detached modda -d başlatılan bir Container’a attach olmak için kullanılır
 	
* docker search <image-name>	
* docker run -it ubuntu	ubuntu image'dan container çalıştırıp terminaline interaktif login olmayı sağlar
* docker commit -m "What did you do to the image" -a "Author Name" container-id repository/new_image_name	
* sudo docker login -u serafettinkaratas -p <myregisterypassword>	
* sudo docker push serafettinkaratas/mynodejsubuntu:<tag>	
* sudo docker push serafettinkaratas/mynodejsubuntu	
* docker -H tcp://127.0.0.1:2375 ps -l	
* DOCKER_OPTS="-H tcp://127.0.0.1:2375"	/etc/default/docker (Docker'ı dış dünyaya açarken dikkatli olmak lazım)
* DOCKER_OPTS="-H unix:///var/run/docker.sock"	unix:///var/run/docker.sock (docker build)
* use the escape sequence Ctrl-p + Ctrl-q	 To detach the tty without exiting the shell
	
* docker history busybox:latest	
* "rm -rf /var/lib/docker
* systemctl restart docker

* "	Should get you back to ground zero. Clearing all images
* sudo docker rmi  serafettin/mynodejsubuntu:0.1	"remove an image by id if there's multiple images (tags) referring to the same image; if you want to remove those images, remove them by name
* remove an image if there's child images (images built from that image), as it would destroy the local build cache"
* sudo docker rmi -f a28a79a0f096	
* sudo docker image prune -a	WARNING! This will remove all images without at least one container associated to them
* sudo docker images --format '{{.Repository}}:{{.Tag}}'	
* docker rmi $(docker images --format '{{.Repository}}:{{.Tag}}')	in order to delete all images at once
* "$ docker build -t myimage:one -<<EOF
* FROM busybox
* RUN echo ""foo""
* EOF
* $ docker tag myimage:one myimage:latest"	
*  sudo  more /home/ubuntu/.docker/config.json	
* 	
* docker build .	Dockerfile bir klasöre konulur ve terminalde bu klasöre gidilerek docker build . komutu çalıştırılır.
* echo. 2>Dockerfile	Dockerfile’ın uzantısı olmadığına dikkat! (komut satırından dosya oluşturmak için echo)
* copy con note.txt	Execute copy con note.txt and type text, finish with Ctrl-Z.
* docker build -t serafettinkaratas/myubuntu:0.1 .	Tag'leme işlemi built sırasında yapılabilir.
* Dockerfile   #comment                                                                                                        * RUN apt-get install -y iputils-ping	Build işlemi sırasında koşturulması gereken komutları belirtmek için kullanılır. Örneğin baz ubuntuImage’ında bulunmayan bir paketin (örneğin ping) oluşturulacak Image’a eklenmesi isteniyorsa RUN apt-get install -y iputils-ping Instruction’ı Dockerfile’a eklenerek Image oluşturulması sırasında Image’a bu paket eklenmiş olur.
	Docker Daemon bir Image’dan Container oluşturulması sürecinde, Image’ı çalıştırmaya hazırladıktan ve gerekli sanallaştırmayı yaptıktan sonra kontrolü Container’ın belirlediği bir komutu çalıştırarak Container’a devretmektedir. CMD ile Image için çalışacak default komut belirlenmektedir. Dockerfile içerisinde sadece bir adet CMD komutu bulunabilir. 
"CMD [ ""/bin/ping"", ""8.8.8.8"" ]                                         ---                                                                    ENTRYPOINT [ ""ping"" ]
CMD [ ""8.8.8.8"" ]                                                      ---                                                                    CMD ping 8.8.8.8"	"#birinci format
#CMD [ ""executable"", ""param1"", ""param2"" ] #exec form
CMD [ ""/bin/ping"", ""8.8.8.8"" ]

#ikinci format 
#ENTRYPOINT [ ""executable"" ] #ENTRYPOINT: çalıştırılabilir dosya (executable)ENTRYPOINT‘den alınır.
#CMD [ ""param1"", ""param2"" ]
ENTRYPOINT [ ""ping"" ]
CMD [ ""8.8.8.8"" ]

#Üçüncü format
#CMD command param1 param2  #shell form, Verilen komut /bin/sh -c‘a parametre olarak verilerek koşturulur.
#Bu formatın kullanılabilmesi için oluşturulan Image’da mutlaka Shell’in eklenmiş olması gereklidir.
CMD ping 8.8.8.8"
	 ENTRYPOINT ["executable", "param1", "param2"]
 docker run serafettinkaratas/myubuntu:0.2 8.8.8.8	 ENTRYPOINT [ "/bin/ping" ]
"ENTRYPOINT [ ""/bin/ping"" ]
CMD [""-help""]"	Container’ın çalıştıracağı executable /bin/ping olarak belirlenmiştir ve kullanıcı bir parametre sağlamadığında -help parametresi verilmesi sağlanmıştır.
docker run serafettinkaratas/myubuntu 	Container parametre verilmeden başlatılmak istendiğinde Container içinde ping -help komutu koşturulur ve help çıktısı oluşur.
docker run serafettinkaratas/myubuntu 8.8.8.8	
EXPOSE	Networking modülü gerek aynı Daemon içindeki Container’lar arasındaki bağlantıyı sağlamakta ve Host ile iletişimi yönetmektedir. Default olarak Networking modülü Container’ların birbirlerinin UDP/TCP port’larına bağlanmalarına izin vermez. Başka Container’larla bir PORT üzerinden iletişim kurmak isteyen Container’lar ya Image’larında EXPOSE komutu ile ilgili portu (default TCP) belirtirler ya da Docker CLI’da --expose <port_number> ile başlatılmaları gereklidir.
EXPOSE	ÖNEMLİ NOT: Belirtilen port Networking modülü tarafından sadece aynı Daemon içerisindeki Container’ların bağlanabileceği şekilde erişime açılmaktadır. Docker’ın koşturulduğu host üzerinden Container’ların port’larına ulaşmak için Docker CLI’da Container başlatılırken -p <port_number>parametresinin verilmesi gereklidir. Uygun olan durumlarda Host’a bütün portları görünür kılmak için EXPOSE edilen portları parametre olarak teker teker -p 80 -p 443 ile vermek yerine -P (büyük P) ile tek parametre ile verebiliriz.
	
	
ENTRYPOINT nginx -g 'daemon off;'	"For normal production (on a server), use the default daemon on; directive so the Nginx server will start in the background. In this way Nginx and other services are running and talking to each other. One server runs many services.

For Docker containers (or for debugging), the daemon off; directive tells Nginx to stay in the foreground. For containers this is useful as best practice is for one container = one process. One server (container) has only one service.

Setting daemon off; is also useful if there's a 3rd party tool like Supervisor controlling your services. Supervisor lets you stop/start/get status for bunches of services at once.

I use daemon off; for tweaking my Nginx config, then cleanly killing the service and restarting it. This lets me test configurations rapidly. When done I use the default daemon on;"
"ADD <src>... <dest>
ADD [""<src>"",... ""<dest>""]"	Oluşturacağımız Image’e Host dosya sisteminden veya internetten yeni bir dosya/klasör eklemek için kullanılır ADD komutu.  İki formatta kullanılabilir, src (source - kaynak) ve dest (destination - hedef) path’lerde boşluk bulunması ihtimaline karşın ikinci formatın kullanılması daha uygun görünmektedir.
ADD [ "./BuildDir/", "/app/bin"]	
ADD [ "https://curl.haxx.se/download/curl-7.50.1.tar.gz", "/tmp/curl.tar.gz" ]	
.dockerignore	ÖNEMLİ NOT: Host klasörde bulunan ve Image’a kopyalanmak istenmeyen dosyalar .dockerignoredosyasının içinde belirtilebilir. Bu dosya tıplı .gitignore‘a benzemektedir.
COPY	ADD komutu ile aynı şekilde kullanılır fakat İnternetten dosya indiremez sadece Host üzerindeki dosya ve klasörleri kopyalayabilir
WORKDIR	WORKDIR Instruction’ı kendisinden sonra gelen RUN, CMD, ENTRYPOINT, COPY and ADD Instruction’larını etkiler ve bu Instruction’lar Daemon tarafından koşturulurken relatif olarak kullanılan path’lerin başına bu Instruction’la sağlanan path’i ekler. 
"WORKDIR /app/src
ADD [ ""./BuildDir/"", ""binaries/""]"	/app/src Container’da WORKDIR olarak belirlendikten sonra ADD Instruction’ı ile Host üzerindeki ./BuildDir/ klasörünün altındaki bütün dosyalar binaries klasörü altına kopyalanmak istenmektedir. WORKDIR olarak /app/src sağlandığı için dosyalar Host’tan /app/src/binaries klasörü altına kopyalanacaklardır.
HEALTHCHECK	Hepimiz çalışır göründüğü halde gerçek işlevini getirmeyen bir servis ve process ile karşılaşmışızdır. Servisi koşturan process’in karşılaştığı içsel bir hata (infinite loop - sonsuz döngü, ilgili Thread’in Exit etmesi, vb) ile aslında dışarıdan sorunsuz görünmesine rağmen işlevini yerine getiremediği durumlardan bahsediyoruz. Docker bu soruna bir çözüm üretmeye çalışmıştır. HEALTHCHECK Instruction’ı tam olarak bu işe yaramaktadır. Bir servis (web sunucu, vb) vermek üzere oluşturulan Image’ın sağlıklı çalışıp çalışmadığının Daemon tarafından sorgulanmasına olanak tanır. Image’ı oluşturarak dışarıya bir servis sunan kişi bu servisin çalışıp çalışmadığını anlamaya yarayacak bir utility sağlayarak sayılan istenmeyen durumdan kaçınmış olur.
HEALTHCHECK --interval=10s --timeout=60s --retries=1 CMD curl -f http://localhost:9876/ || exit 1	Aşağıda verilen örnekte 10 saniyede bir koşturulan curl -f http://localhost:9876 komutu -curl ile yerel olarak 9876 portunda çalıştırılan web sunucudan ana sayfayı isteyen komut- ile maksimum 60 saniyede bir çıktı alıp alamadığına bakar eğer alamıyorsa Container’ın health status‘unu unhealthy olarak işaretler, eğer cevap alırsa container’ı bu kaz success ile işaretler.
docker build -t  serafettinkaratas/mywebnginx:0.1 .                                        docker images                                                                  docker run -p 8080:80 serafettinkaratas/mywebnginx:0.1                         	"Dockerfile                                                                                           FROM ubuntu:latest

MAINTAINER Serafettin <serafettin@gmail.com>

# Paket listelerini download et
RUN apt-get update && apt-get upgrade

# Nginx paketini yükle
RUN apt-get install -y nginx

ADD [ ""./index.html"", ""/var/www/html/"" ]

EXPOSE 80

ENTRYPOINT nginx -g 'daemon off;'"
	
	
	
	
**Here is a summary of currently available (version 0.7.1) docker commands:	**

* attach: Attach to a running container	
* build:  Build a container from a Dockerfile	
* commit: Create a new image from a container's changes	
* cp:     Copy files/folders from the containers filesystem to the host path	
* diff:       Inspect changes on a container's filesystem	
* events: Get real time events from the server	
* export: Stream the contents of a container as a tar archive	
* history:    Show the history of an image	
* images: List images	
* import: Create a new filesystem image from the contents of a tarball	
* info:   Display system-wide information	
* insert: Insert a file in an image	
* inspect:    Return low-level information on a container	
* kill:       Kill a running container	
* load:   Load an image from a tar archive	
* login:  Register or Login to the docker registry server	
* logs:   Fetch the logs of a container	
* port:   Lookup the public-facing port which is NAT-ed to PRIVATE_PORT	
* ps:     List containers	
* pull:       Pull an image or a repository from the docker registry server	
* push:   Push an image or a repository to the docker registry server	
* restart:    Restart a running container	
* rm:     Remove one or more containers	
* rmi:        Remove one or more images	
* run:        Run a command in a new container	
* save:   Save an image to a tar archive	
* search: Search for an image in the docker index	
* start:  Start a stopped container	
* stop:   Stop a running container	
* tag:        Tag an image into a repository	
* top:        Lookup the running processes of a container	
* version:    Show the docker version information	

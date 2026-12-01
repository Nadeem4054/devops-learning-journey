Docker Notes

My Docker learning journey. I add new commands here as I learn them.

Install Docker
Basics
Image: a read-only template.
Container: a running or stopped instance of an image.
Images
Command	Explanation
docker pull nginx	Download an image
docker images	List images
docker rmi nginx	Delete an image
Containers
Command	Explanation
docker run -d --name web -p 8080:80 nginx	Create and start a container
docker run -it ubuntu bash	Start a container and open its shell
docker ps	List running containers
docker ps -a	List all containers
docker start web	Start a stopped container
docker stop web	Stop a container
docker rm web	Delete a stopped container
docker container prune	Delete all stopped containers
docker exec -it web bash	Enter a running container
Troubleshooting
Command	Explanation
docker logs web	Show container output
docker logs -f web	Follow logs live
docker inspect web	Show full details as JSON
docker context ls	Show which Docker you are connected to
Networks
Command	Explanation
docker network ls	List networks
docker network create mynet	Create a custom bridge network
docker run -d --name app --network mynet nginx	Run a container on that network
docker network inspect mynet	See connected containers
docker network rm mynet	Delete an unused network

Types: bridge, host, none, overlay, macvlan, ipvlan.

Volumes
Command	Explanation
docker volume create mydata	Create a volume
docker volume ls	List volumes
docker volume inspect mydata	Show volume details
docker run -d -v mydata:/data --name db-test nginx	Mount a volume
docker volume rm mydata	Delete an unused volume and its data
New Commands
Command	Explanation
	

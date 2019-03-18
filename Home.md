Welcome to the openstreetmap-tile-server wiki!

## Benchmark

| Version       | System           | import       | comment   |
| ------------- |:----------------:| -------      | --------  |
|ca32b80        | AMD Ryzon 8 core | Berlin 53M   | 91 s      |
|ca32b80        | AMD Ryzon 8 core | Germany 3.0G | 12000 s   |

## Questions
Q: can I import data during tile server is running? <br>
A: ???

## Useful comands
### reset docker volumes
```
docker volume rm openstreetmap-rendered-tiles
docker volume create openstreetmap-rendered-tiles
docker volume rm openstreetmap-data 
docker volume create openstreetmap-data
```
### read docker volume size
`docker system df -v
`


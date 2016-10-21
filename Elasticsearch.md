* plugins
 * head plugin
 * [search guard plugin](https://github.com/floragunncom/search-guard)
* tools 
 * [curator](https://github.com/elastic/curator)
 
    ```
mkdir curator
cd curator
wget https://raw.githubusercontent.com/elastic/curator/master/Dockerfile
docker build .
docker run -ti --rm -v"$PWD":/root/.curator curator /root/.curator/del_indice.yml
    ```
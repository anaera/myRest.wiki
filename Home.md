### Welcome to the myRest wiki!

myRest-сервлет, транслирующий асинхронные запросы, посылаемые контроллером MegaD, в запросы restAPI OPENHAB. Для синхронных запросов к контроллеру можно использовать стандартный HTTP binding OPENHAB.

Эти задачи можно решать создаваемым MegaD binding. Он формализует запросы к megaD, однако лишает разработчика гибко обрабатывать запросы от MegaD.

Мне интересней использовать сервлет, поскольку он позволяет гибко сочленять порты MegaD и итемы OPENHAB и осуществлять "на лету" обработку запроса. Однако дело вкуса.

Сервлет написан на JAVA и запускается на вебсервере JETTY на котором работает OPENHAB. Поэтому ему не требуется никаких дополнительных ресурсов.

Для работы сервлета необходимо в каталоге /usr/share/openhab/webapps/ разместить структуру каталогов с исполняемым, библиотечным и конфигурационным файлами [myRest](https://github.com/anaera/myRest/tree/master/myRestest).
В конфигурационном файле
`
<!DOCTYPE web-app PUBLIC '-//Sun Microsystems, Inc.//DTD
  Web Application 2.3//EN' 'http://java.sun.com/dtd/web-app_2_3.dtd'>
 
<web-app>
 
  <servlet>
    <servlet-name>rest</servlet-name>
    <servlet-class>my.rest.SrvltMyRest</servlet-class>
  </servlet>
 
  <servlet-mapping>
    <servlet-name>rest</servlet-name>
    <url-pattern>/rest</url-pattern>
  </servlet-mapping>
 
</web-app>`
 указывается имя исполняемого файла-имя класса и имя ресурса в HTTP запросе.




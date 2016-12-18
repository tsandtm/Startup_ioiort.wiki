# 1. Copy thư mục **dist **trong project ( thư mục chưa tất cả các file *.js )
# 2. Trỏ đường dẫn tới tên miền trên iinode
# 3. Chỉnh sửa file index.js hoặc app.js 
*  Chỉnh sửa port localhost từ xxxx thành **process.env.PORT** 
`app_1.default.listen(process.env.PORT);`

# 4. Tạo file web.config
Chú ý phần hello.js thay bằng tên file server.js của mình ( app.js )
`<configuration>`

  `<system.webServer>`

    `<handlers>`

      `<add name="iisnode" path="hello.js" verb="*" modules="iisnode" />`

    `</handlers>`

   `<iisnode     `

      `node_env="%node_env%"`

      `nodeProcessCountPerApplication="1"`

      `maxConcurrentRequestsPerProcess="1024"`

      `maxNamedPipeConnectionRetry="100"`

      `namedPipeConnectionRetryDelay="250"  `

      `maxNamedPipeConnectionPoolSize="512"`

      `maxNamedPipePooledConnectionAge="30000"`

      `asyncCompletionThreadCount="0"`

      `initialRequestBufferSize="4096"`

      `maxRequestBufferSize="65536"`

      `watchedFiles="*.js;iisnode.yml"`

      `uncFileChangesPollingInterval="5000"`

      `gracefulShutdownTimeout="60000"`

      `loggingEnabled="true"`

      `logDirectory="iisnode"`

      `debuggingEnabled="true"`

      `debugHeaderEnabled="false"`

      `debuggerPortRange="5058-6058"`

      `debuggerPathSegment="debug"`

      `maxLogFileSizeInKB="128"`

      `maxTotalLogFileSizeInKB="1024"`

      `maxLogFiles="20"`

      `devErrorsEnabled="true"`

      `flushResponse="false" `

      `enableXFF="false"`

      `promoteServerVars=""`

      `configOverrides="iisnode.yml"`
     `/>`

  `</system.webServer>`

`</configuration>`

 # 5. Setup file Config Database ! Port thành Localhost và Database cần trỏ tới
**Chi tiết ở https://github.com/tjanczuk/iisnode/blob/master/src/samples/configuration/web.config**
### Vô Start Server vô xem phần thưởng nào

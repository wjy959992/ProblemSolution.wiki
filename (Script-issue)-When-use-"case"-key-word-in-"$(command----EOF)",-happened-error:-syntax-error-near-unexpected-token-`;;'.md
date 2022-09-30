# Description
When the code follow this, show the error: syntax error near unexpected token `;;'
`results=$(bash ../Login/login.sh -mn ${mgmtId} << 'EOF'`
    `sudo -i`
    `source /root/openstack-configs/openrc`

    `hostname="$(hostname)"`
    `CV="$(ciscovim version | grep "Version" | awk '{print }')"`
    `installerName="installer-${CV}"`

    `cd`
    `validations=$(md5sum /root/${installerName}/clouddeploy/validations.py | awk '{print }')`
    `restapi=$(md5sum /root/${installerName}/tools/restapi.py | awk '{print }')`
    `patchMd5="vd: ${validations}, rt: ${restapi}"`

    `case ${patchMd5} in`
      `"vd: 851de1030ea67f58e24f03572f5c0142, rt: 485d2c2b02e065c3d62dba610815a133") patch="A.17"`
      `;;`
      `"vd: 125ad55e9df112620fbdf71cc50ed503, rt: ") patch="A.19"`
      `;;`
      `"vd: 98123e12af5a26edf2ffb2c39cba727a, rt: ") patch="A.26"`
      `;;`
      `"vd: 3b3c8ea6e3e9749faaf2095abe9d000e, rt: ") patch="A.28"`
      `;;`
      `"vd: 152ce3f18f435b3712b3e5ca675c085f, rt: 72efc87166b816a5da77524bbcc8931d") patch="B.13"`
      `;;`
      `*) patch="No patchMd5"`
      `;;`
    `esac`

    `case ${patch} in`
      `"A.17" | "A.19" | "A.26" | "A.28")`
        `if [[ "${CV}" == "3.2.1" ]]; then`
          `echo "- Hostname: ${hostname}; Ciscovim Version: ${CV}; Match Results: ${patch} Match the current version."`
        `else`
          `echo "- Hostname: ${hostname}; Ciscovim Version: ${CV}; Match Results: ${patch}"`
        `fi`
      `;;`
      `"B.13")`
        `if [[ "${CV}" == "3.2.2" ]]; then`
          `echo "- Hostname: ${hostname}; Ciscovim Version: ${CV}; Match Results: ${patch} Match the current version."`
        `else`
          `echo "- Hostname: ${hostname}; Ciscovim Version: ${CV}; Match Results: ${patch}"`
        `fi`
      `;;`
      `*)`
        `echo "- Hostname: ${hostname}; Ciscovim Version: ${CV}; Match Results: ${patchMd5}"`
      `;;`
    `esac`
`EOF`
`)`
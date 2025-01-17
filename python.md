## 全局取消ssl认证


```
## 这个方法大部分都不太能用
import ssl  \n
ssl._create_default_https_context = ssl._create_unverified_context
```


```
## 这个方法很好用  https://qastack.cn/programming/15445981/how-do-i-disable-the-security-certificate-check-in-python-requests
###########使用第三方模块全局禁用 verify###########################
import contextlib

import requests
from urllib3.exceptions import InsecureRequestWarning


old_merge_environment_settings = requests.Session.merge_environment_settings

@contextlib.contextmanager
def no_ssl_verification():
    opened_adapters = set()

    def merge_environment_settings(self, url, proxies, stream, verify, cert):
        # Verification happens only once per connection so we need to close
        # all the opened adapters once we're done. Otherwise, the effects of
        # verify=False persist beyond the end of this context manager.
        opened_adapters.add(self.get_adapter(url))

        settings = old_merge_environment_settings(self, url, proxies, stream, verify, cert)
        settings['verify'] = False

        return settings

    requests.Session.merge_environment_settings = merge_environment_settings

    try:
        with warnings.catch_warnings():
            warnings.simplefilter('ignore', InsecureRequestWarning)
            yield
    finally:
        requests.Session.merge_environment_settings = old_merge_environment_settings

        for adapter in opened_adapters:
            try:
                adapter.close()
            except:
                pass

with no_ssl_verification():
    filename = download(url, path=download_dir, overwrite=overwrite, sha1_hash=checksum)
```


## jupyter notebook添加环境
`python -m ipykernel install --user --name gapartnet`

## pip 下载依赖并本地安装
pip download -r requestments.txt
pip -r requestments.txt  --no-index --find-links .



1. Python (使用 requests 库)
将 verify 参数设置为 False：

python
复制
编辑
import requests

url = "https://example.com"
response = requests.get(url, verify=False)
print(response.content)
注意: 使用此方法时，您可能会看到 InsecureRequestWarning。可以通过以下代码关闭警告：

python
复制
编辑
import requests
from requests.packages.urllib3.exceptions import InsecureRequestWarning

# 禁用警告
requests.packages.urllib3.disable_warnings(InsecureRequestWarning)

url = "https://example.com"
response = requests.get(url, verify=False)
print(response.content)
2. Python (使用 urllib 或 urllib3)
如果使用的是 urllib，可以全局关闭 SSL 验证：

python
复制
编辑
import ssl
import urllib.request

# 全局关闭 SSL 验证
ssl._create_default_https_context = ssl._create_unverified_context

url = "https://example.com"
response = urllib.request.urlopen(url)
print(response.read())
如果使用 urllib3，可以通过 disable_warnings 和 cert_reqs 参数关闭验证：

python
复制
编辑
import urllib3

# 忽略警告
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

http = urllib3.PoolManager(cert_reqs='CERT_NONE')
response = http.request('GET', 'https://example.com')
print(response.data)

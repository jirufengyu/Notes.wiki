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
# Currency

Alfred Workflow Currency Exchange. Convert any currency to CNY.

## API

1. Apply for [Juhe's currency exchange API (全球汇率查询换算)](https://www.juhe.cn/docs/api/id/80) and copy its AppKey from 我的 API.
2. In Alfred Preferences, open **Workflows** and select **CurrencyPython**.
3. Click `[x]` in the workflow editor, open **Environment Variables**, and paste the key into the value field for `app_key`. Save your changes.

![app_key](app_key.jpg)

## Usage
```
usd 100
```

![usd](usd.jpg)

```
jpy 1000
```

![jpy](jpy.jpg)

Press enter than the result will copy to you clipboard.

## Customize

Here is the code in workflow editor.

```shell
python3 Calculate.py THB CNY $1
```

You can convert any currency to another by modify the Script text field, like THB to CNY.

![customize](customize.jpg)
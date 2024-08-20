[悪どいぞ翻訳API無料公開する方法](https://blog.nybeyond.com/learning/how-to-publish-a-free-sinister-translation-api/) の手順に従って実装するので
コードは以下の通り



```javascript
function doPost(e) {
    try {
        // リクエストボディを取得し、JSONとしてパースする
        var p = JSON.parse(e.postData.contents);

        // 必要なパラメータが存在するかチェック
        if (!p.text || !p.sourceLanguageCode || !p.targetLanguageCode) {
            return createResponse(400, "Bad Request", "Missing required parameters: text, sourceLanguageCode, or targetLanguageCode.");
        }

        // LanguageAppクラスを用いて翻訳を実行
        var translatedText = LanguageApp.translate(p.text, p.sourceLanguageCode, p.targetLanguageCode);

        // レスポンスを返す
        return createResponse(200, translatedText);
    } catch (error) {
        // エラーが発生した場合のレスポンス
        return createResponse(500, "Internal Server Error", error.message);
    }
}

function createResponse(statusCode, text, errorMessage) {
    var body = {
        code: statusCode,
        text: text,
        error: errorMessage || null
    };
    return ContentService.createTextOutput()
        .setMimeType(ContentService.MimeType.JSON)
        .setContent(JSON.stringify(body));
}

```

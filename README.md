<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Rocket Soccer</title>
  <meta name="robots" content="noindex,nofollow">

  <base href="https://cdn.jsdelivr.net/gh/bubbls/UGS-Assets@main/rocket%20soccer%20derby/">

  <script>
    window.fileMergerConfig = {
      files: [
        { name: 'RSD 1.1.0rc4.data.unityweb', parts: 2 },
        { name: 'RSD 1.1.0rc4.wasm.code.unityweb', parts: 2 },
        { name: 'RSD 1.1.0rc4.wasm.framework.unityweb', parts: 1 }
      ],
      basePath: 'Build/',
      debug: false
    };
  </script>

  <script src="https://cdn.jsdelivr.net/gh/bubbls/UGS-Assets@main/merge.js"></script>

  <script>
    window.config = {
      loader: 'unity',
      debug: false,
      maxRatio: 16 / 9,
      minRatio: 9 / 16,
      title: 'Rocket Soccer',
      unityWebglBuildUrl: 'Build/RSD 1.1.0rc4.json',
      unityWebglLoaderUrl: 'UnityLoader.js'
    };
  </script>
</head>

<body>
  <script src="master-loader.js"></script>
</body>
</html>

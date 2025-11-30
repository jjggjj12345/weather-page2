<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>和风天气</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: sans-serif; }
        body { min-height: 100vh; background: linear-gradient(135deg, #45c4b0, #1e3c72); color: #fff; padding: 20px 15px; }
        .search-bar { display: flex; gap: 8px; margin-bottom: 30px; }
        .search-bar input { flex: 1; height: 40px; border: none; border-radius: 20px; padding: 0 15px; background: rgba(255,255,255,0.2); color: #fff; }
        .search-bar button { width: 80px; height: 40px; border: none; border-radius: 20px; background: rgba(255,255,255,0.3); color: #fff; cursor: pointer; }
        .current-weather { text-align: center; margin-bottom: 30px; }
        .current-weather .city { font-size: 22px; margin-bottom: 5px; }
        .current-weather .update-time { font-size: 14px; margin-bottom: 10px; color: #

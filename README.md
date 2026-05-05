Для работы с приложением вставьте url ссылку:https://script.google.com/macros/s/AKfycbyAUg0IzMRt2jmX2x3VH-FyUWXrtRitwRMag-GOSaptzsVPPCHRux0Y0qu3lPqq3l9YvA/exec
Скрипт в google scripts:
function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    
    // Добавляем заголовки если таблица пустая
    if (sheet.getLastRow() === 0) {
      sheet.appendRow([
        'Timestamp', 'Action', 'Details', 'User Agent', 
        'Screen Size', 'Object Count', 'Line Count', 'Full Data'
      ]);
    }
    
    sheet.appendRow([
      data.timestamp || new Date().toISOString(),
      data.action || 'unknown',
      data.details || '',
      data.userAgent || '',
      data.screenSize || '',
      data.objectCount || '',
      data.lineCount || '',
      JSON.stringify(data)
    ]);
    
    return ContentService.createTextOutput(JSON.stringify({status: 'ok'}));
  } catch(err) {
    return ContentService.createTextOutput(JSON.stringify({error: err.toString()}));
  }
}

function doGet() {
  return ContentService.createTextOutput("✅ Сервер работает. Используйте POST запросы для логирования.");
}

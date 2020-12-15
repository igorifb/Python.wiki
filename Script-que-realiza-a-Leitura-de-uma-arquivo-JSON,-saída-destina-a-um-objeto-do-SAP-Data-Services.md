import json

collectionSize = Collection.Size()
JSON_FILE_NAME  = DataManager.NewDataRecord()

print('PYTHON: INCIANDO LEITURA DO ARQUIVO JSON - EQUIPAMENTOS')

for recNum in range(collectionSize, 0, -1):
	Collection.GetRecord(JSON_FILE_NAME, recNum)
	json_object = json.loads(JSON_FILE_NAME.GetField(u'JSON_FILE_NAME'))
	
	for item in json_object:
		RSrecord = DataManager.NewDataRecord(1)
		print('    LENDO ID: ' + str(item['id']))
		RSrecord.SetField(u'id',unicode(item['id']))
		RSrecord.SetField(u'nome',unicode(item['nome']))
		RSrecord.SetField(u'numeroSerie',unicode(item['numeroSerie']))
		RSrecord.SetField(u'dataHoraUltimaLeitura',unicode(item['dataHoraUltimaLeitura']))
		RSrecord.SetField(u'latitude',unicode(item['latitude']))
		RSrecord.SetField(u'longitude',unicode(item['longitude']))
		RSrecord.SetField(u'versaoFirmware',unicode(item['versaoFirmware']))
		RSrecord.SetField(u'dadosExtras',unicode(item['dadosExtras']))
		Collection.AddRecord(RSrecord)
		del RSrecord

	
		
print('PYTHON: FINANLIZANDO LEITURA DO ARQUIVO JSON - EQUIPAMENTOS')	

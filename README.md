# -<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>노인복지관 수강생 모집 관리 도구</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.3.2/papaparse.min.js"></script>
    <style>
        body { font-family: 'Inter', sans-serif; }
        .tab-active { border-bottom: 2px solid #3b82f6; color: #3b82f6; }
    </style>
</head>
<body class="bg-gray-50 min-h-screen p-4 md:p-8">
    <div class="max-w-6xl mx-auto bg-white rounded-2xl shadow-xl p-6">
        <h1 class="text-2xl font-bold mb-6 text-gray-800">📋 수강생 모집 관리 도구</h1>
        
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
            <div class="p-4 border rounded-xl bg-gray-50">
                <label class="block font-semibold mb-2 text-sm text-gray-700">1. 네이버폼 결과 파일 (CSV) 업로드</label>
                <input type="file" id="csvFile" accept=".csv" class="w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100">
            </div>
            <div class="p-4 border rounded-xl bg-gray-50">
                <label class="block font-semibold mb-2 text-sm text-gray-700">2. 정보화 프로그램 명 (쉼표로 구분)</label>
                <textarea id="itPrograms" class="w-full h-16 p-2 rounded-lg border text-sm" placeholder="스마트폰 기초, 컴퓨터 활용, 키오스크 교육..."></textarea>
            </div>
        </div>

        <div class="mb-8">
            <label class="block font-semibold mb-2 text-sm text-gray-700">3. 프로그램별 정원 설정 (이름:정원, 줄바꿈으로 구분)</label>
            <textarea id="capacities" class="w-full h-32 p-2 rounded-lg border text-sm font-mono" placeholder="댄스교실:20&#10;스마트폰 기초:15"></textarea>
            <button onclick="processData()" class="mt-4 w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl transition">데이터 분석 및 분류 시작</button>
        </div>

        <div id="results" class="hidden">
            <div class="flex space-x-4 border-b mb-4">
                <button onclick="showTab('valid')" class="px-4 py-2 font-medium tab-active" id="btn-valid">확정/대상자</button>
                <button onclick="showTab('duplicates')" class="px-4 py-2 font-medium" id="btn-duplicates">중복/규정위반</button>
            </div>
            <div id="table-container" class="overflow-x-auto"></div>
        </div>
    </div>

    <script>
        let processedData = null;

        function showTab(type) {
            document.querySelectorAll('.flex > button').forEach(b => b.classList.remove('tab-active'));
            document.getElementById(`btn-${type}`).classList.add('tab-active');
            renderTable(type);
        }

        async function processData() {
            const fileInput = document.getElementById('csvFile').files[0];
            if (!fileInput) return alert('파일을 업로드하세요.');

            const itPrograms = document.getElementById('itPrograms').value.split(',').map(s => s.trim());
            const capacityLines = document.getElementById('capacities').value.split('\n');
            const capacities = {};
            capacityLines.forEach(line => {
                const [name, cap] = line.split(':');
                if (name) capacities[name.trim()] = parseInt(cap);
            });

            Papa.parse(fileInput, {
                header: true,
                skipEmptyLines: true,
                complete: function(results) {
                    analyze(results.data, itPrograms, capacities);
                }
            });
        }

        function analyze(data, itList, capacities) {
            // 구조 가정: [이름, 프로그램명, 연락처]
            const groups = {}; // 프로그램별 그룹
            const userHistory = {}; // 사용자별 신청 내역

            data.forEach((row, idx) => {
                const name = row['이름'] || row['성함'];
                const prog = row['프로그램명'];
                if (!userHistory[name]) userHistory[name] = [];
                userHistory[name].push({ prog, row, id: idx });
            });

            // 분류 알고리즘
            const results = { valid: [], lottery: [], duplicates: [], itViolation: [] };

            Object.entries(userHistory).forEach(([name, apps]) => {
                // 1. 정보화 프로그램 위반 체크
                const itApps = apps.filter(a => itList.includes(a.prog));
                if (itApps.length > 1) {
                    apps.forEach(a => results.itViolation.push({...a, reason: '정보화 프로그램 초과'}));
                    return;
                }

                // 2. 개별 프로그램 분석
                apps.forEach(a => {
                    // 동일 프로그램 중복 체크 (간단히 이름+프로그램명 중복시)
                    if (apps.filter(x => x.prog === a.prog).length > 1) {
                        results.duplicates.push({...a, reason: '동일 프로그램 중복'});
                    } else {
                        results.valid.push(a);
                    }
                });
            });

            // 3. 추첨 대상자 분류 (정원 1.5배 초과시)
            const finalGroups = {};
            results.valid.forEach(item => {
                if (!finalGroups[item.prog]) finalGroups[item.prog] = [];
                finalGroups[item.prog].push(item);
            });

            const finalData = { list: [], lottery: [] };
            Object.keys(finalGroups).forEach(prog => {
                const limit = capacities[prog] || 20;
                const applicants = finalGroups[prog];
                if (applicants.length > (limit * 1.5)) {
                    results.lottery.push(...applicants.map(a => ({...a, reason: `정원 초과(${applicants.length}명)`})));
                } else {
                    finalData.list.push(...applicants);
                }
            });

            processedData = { ...results, valid: finalData.list };
            document.getElementById('results').classList.remove('hidden');
            showTab('valid');
        }

        function renderTable(type) {
            const container = document.getElementById('table-container');
            const data = (type === 'valid') ? processedData.valid : [...processedData.duplicates, ...processedData.itViolation, ...processedData.lottery];
            
            let html = `<table class="w-full text-sm text-left">
                <thead class="bg-gray-100 uppercase">
                    <tr><th class="p-3">이름</th><th class="p-3">프로그램</th><th class="p-3">상태/사유</th></tr>
                </thead>
                <tbody>`;
            
            data.forEach(item => {
                html += `<tr class="border-b">
                    <td class="p-3">${item.row['이름'] || '알수없음'}</td>
                    <td class="p-3">${item.prog}</td>
                    <td class="p-3">${item.reason || '정상'}</td>
                </tr>`;
            });
            html += `</tbody></table>`;
            container.innerHTML = html;
        }
    </script>
</body>
</html>

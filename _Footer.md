```
import puppeteer, { Browser, Page } from 'puppeteer';
import { google } from 'googleapis';
import path from 'path';
import * as cron from 'node-cron';
import { getJsonBlogLinks } from './json';

// Google Sheets API 설정
const SCOPES = ['https://www.googleapis.com/auth/spreadsheets'];
const CREDENTIALS_PATH = path.join(__dirname, '../credentials.json'); // 서비스 계정 키 파일 경로
const SHEET_ID = '1Lguf730Lb9YxuZ7cPA3AAOqbwckFuoDQRRRpkeg76TM'; // Google Sheets ID
const RANGE = '내 블로그 게시글 주소!D2:D5'; // 데이터 범위

const auth = new google.auth.GoogleAuth({
  keyFile: CREDENTIALS_PATH,
  scopes: SCOPES,
});
// console.log('auth', auth);
const sheets = google.sheets({ version: 'v4', auth });

// Google Sheets에서 링크 가져오기
async function getBlogLinks(): Promise<string[]> {
  const response = await sheets.spreadsheets.values.get({
    spreadsheetId: SHEET_ID,
    range: RANGE,
  });
  const rows = response.data.values || [];
  return rows.map(row => row[0] as string);
}

async function getNeighbors(): Promise<string[]> {
  const response = await sheets.spreadsheets.values.get({
    spreadsheetId: SHEET_ID,
    range: '서로이웃 블로그 주소!C2:C1000',
  });
  const rows = response.data.values || [];
  return rows.map(row => row[0] as string);
}

async function saveToGoogleSheets(data: string[]): Promise<void> {
  const resource = {
    values: data.map(item => [item]), // 데이터를 2차원 배열로 변환
  };
  
  await (sheets as any).spreadsheets.values.update({
    spreadsheetId: SHEET_ID,
    range: '서로이웃 블로그 주소!C2', // 저장할 범위 시작점
    valueInputOption: 'RAW', // 데이터 입력 방식
    resource,
  });
}


  // 블로그 크롤링
let count = 0;
cron.schedule('0 */2 * * * *', async () => {
  count++;
  const browser: Browser = await puppeteer.launch({ headless: true });
  const page: Page = await browser.newPage();
  const blogLinks = await getJsonBlogLinks();

  const randomLinks = getRandomElements(blogLinks, 3);

  for (const blogLink of randomLinks) {
    await page.goto(blogLink);
    await autoScroll(page, 5, 5000);
    // await extractLinks(page, '.list_area__AEVAZ', setList);
    await delay(2000);
  }
  console.log(count);
});

// 랜덤 요소 선택 함수
function getRandomElements(array: any[], count: number): any[] {
  const shuffled = array.sort(() => 0.5 - Math.random()); // 배열을 랜덤으로 섞음
  return shuffled.slice(0, count); // 앞에서 원하는 개수만큼 선택
}


// (async () => {
//   const blogLinks = await getBlogLinks();
//   const setList: Set<string> = new Set();
//   const browser: Browser = await puppeteer.launch({ headless: false });
//   const page: Page = await browser.newPage();

//   // 로그인
//   await login(page, 'newcj_', '9`DH1!^oHn;wu5qt');

//   // 블로그 크롤링
//   for (const blogLink of blogLinks) {
//     await page.goto(blogLink);
//     await autoScroll(page, 5, 2000);
//     await extractLinks(page, '.list_area__AEVAZ', setList);
//     await delay(1000);
//   }

//   // 필터링된 리스트를 Google Sheets에 저장
//   const neighbors = await getNeighbors();
//   const filteredList = [...setList].filter(link => !blogLinks.includes(link));

//   if (filteredList.length > 0) {
//     await saveToGoogleSheets(filteredList);
//   } else {
//     console.log("No new data to save.");
//   }
//   await browser.close();
// })();

async function login(page: Page, id: string, pw: string): Promise<void> {
  await page.goto('https://nid.naver.com/nidlogin.login');
  await page.type('#id', id);
  await page.type('#pw', pw);
  await page.click('.btn_login');
  await page.waitForNavigation();
}

async function autoScroll(page: Page, scrollCount: number, delayTime: number): Promise<void> {
  for (let i = 0; i < scrollCount; i++) {
    await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
    await delay(delayTime);
  }
}

async function extractLinks(page: Page, selector: string, setList: Set<string>): Promise<void> {
  await page.waitForSelector(selector);
  const links: string[] = await page.$$eval(`${selector} a`, elements =>
    elements.map(element => (element as HTMLAnchorElement).href)
  );
  links.forEach(link => setList.add(link));
}

function delay(time: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, time));
}




export const getJsonBlogLinks = () => {
    return [
        'https://m.blog.naver.com/bora6512/223702070442?recommendCode=2&recommendTrackingCode=2',
        'https://m.blog.naver.com/bora6512/223708482976?recommendCode=2&recommendTrackingCode=2',
        'https://m.blog.naver.com/bora6512/223708994758?recommendCode=2&recommendTrackingCode=2',
        'https://m.blog.naver.com/bora6512/223711123784?recommendCode=2&recommendTrackingCode=2',
        'https://m.blog.naver.com/bora6512/223604864213?recommendCode=2&recommendTrackingCode=2',
        'https://m.blog.naver.com/bora6512/223101805415?recommendCode=2&recommendTrackingCode=2',
        'https://blog.naver.com/boldiary/223728401230',
        'https://blog.naver.com/boldiary/223727338678',
        'https://blog.naver.com/boldiary/223726245701',
        'https://blog.naver.com/boldiary/223725144162',
        'https://blog.naver.com/boldiary/223723616263',
        'https://blog.naver.com/boldiary/223722441784',
        'https://blog.naver.com/boldiary/223721064456',
        'https://blog.naver.com/boldiary/223719492453',
        'https://blog.naver.com/boldiary/223718328199',
        'https://blog.naver.com/boldiary/223717569088',
        'https://blog.naver.com/boldiary/223715834544',
        'https://blog.naver.com/boldiary/223715208274',
        'https://blog.naver.com/boldiary/223714684995',
        'https://blog.naver.com/boldiary/223713224044',
        'https://blog.naver.com/boldiary/223712139124',
        'https://blog.naver.com/boldiary/223711618151',
        'https://blog.naver.com/boldiary/223711123784',
        'https://blog.naver.com/boldiary/223710131001',
        'https://blog.naver.com/boldiary/223710126819',
        'https://blog.naver.com/boldiary/223708994758',
        'https://blog.naver.com/boldiary/223708482976',
        'https://blog.naver.com/boldiary/223708472892',
        'https://blog.naver.com/boldiary/223707649991',
        'https://blog.naver.com/boldiary/223707611479',
        'https://blog.naver.com/boldiary/223707601234',
        'https://blog.naver.com/boldiary/223705501491',
        'https://blog.naver.com/boldiary/223702079142',
        'https://blog.naver.com/boldiary/223702070442',
        'https://blog.naver.com/boldiary/223698323467',
        'https://blog.naver.com/boldiary/223696971110',
        'https://blog.naver.com/boldiary/223690291957',
        'https://blog.naver.com/boldiary/223689689169',
        'https://blog.naver.com/boldiary/223688223396',
        'https://blog.naver.com/boldiary/223687030029',
        'https://blog.naver.com/boldiary/223686530824',
        'https://blog.naver.com/boldiary/223684879436',
        'https://blog.naver.com/boldiary/223683710252',
        'https://blog.naver.com/boldiary/223681899350',
        'https://blog.naver.com/boldiary/223680713252',
        'https://blog.naver.com/boldiary/223679426765',
        'https://blog.naver.com/boldiary/223679028369',
        'https://blog.naver.com/boldiary/223675427613',
        'https://blog.naver.com/boldiary/223667997972',
        'https://blog.naver.com/boldiary/223663915452',
        'https://blog.naver.com/boldiary/223662043149',
        'https://blog.naver.com/boldiary/223659228609',
        'https://blog.naver.com/boldiary/223656768527',
        'https://blog.naver.com/boldiary/223654859804',
        'https://blog.naver.com/boldiary/223652797541',
        'https://blog.naver.com/boldiary/223652741120',
    ]
}

```

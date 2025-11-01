Установка зависимостей: Установите SDK и библиотеку для кошелька (ethers.js для Ethereum).

npm install opensea-js ethers

API-ключ: Получите бесплатный API-ключ на opensea.io (раздел API в настройках аккаунта).
Кошелёк: Подключите Ethereum-кошелёк (например, MetaMask) с достаточным балансом ETH для газа и оплаты NFT. Используйте приватный ключ только в безопасной среде.
Блокчейн: Скрипт ориентирован на Ethereum Mainnet, но SDK поддерживает Polygon, Optimism и другие (укажите network).
Важно: OpenSea перешёл на Seaport с 2022 года. Старые методы (Wyvern) устарели; используйте Seaport для новых ордеров.

Пример скрипта (Node.js)Вот простой асинхронный скрипт для покупки одного NFT по существующему ордеру на продажу. Замените placeholders на реальные значения. Скрипт получает ордер по токену и выполняет покупку.javascript

const { OpenSeaPort, Network } = require('opensea-js');
const { WyvernProtocol } = require('@0xprotocol/utils'); // Для подписи, если нужно
const { ethers } = require('ethers');

// Ваш приватный ключ от кошелька (НИКОГДА не храните в коде в продакшене! Используйте .env)
const PRIVATE_KEY = '0xYOUR_PRIVATE_KEY_HERE'; // Пример: 0x123...

// API-ключ от OpenSea (обязателен для высоких лимитов)
const API_KEY = 'YOUR_OPENSEA_API_KEY';

// Конфигурация сети (mainnet или testnet)
const NETWORK = Network.Main; // Или Network.Rinkeby для теста

// Адрес контракта NFT и ID токена
const CONTRACT_ADDRESS = '0xCONTRACT_ADDRESS_HERE'; // Адрес ERC-721/1155 контракта
const TOKEN_ID = 123; // ID токена NFT

// RPC-провайдер (Alchemy, Infura)
const PROVIDER_URL = 'https://eth-mainnet.alchemyapi.io/v2/YOUR_ALCHEMY_KEY';

async function buyNft() {
  // Подключение провайдера и кошелька
  const provider = new ethers.providers.JsonRpcProvider(PROVIDER_URL);
  const wallet = new ethers.Wallet(PRIVATE_KEY, provider);
  const accountAddress = wallet.address;

  // Инициализация OpenSeaPort (Seaport по умолчанию)
  const seaport = new OpenSeaPort(provider, {
    network: NETWORK,
    apiKey: API_KEY,
  });

  try {
    // Получаем ордера на продажу для токена
    console.log('Загрузка ордеров на продажу...');
    const { orders } = await seaport.getOrders({
      assetContractAddress: CONTRACT_ADDRESS,
      tokenIds: [TOKEN_ID.toString()],
      side: 'sell', // Ордера на продажу
      saleKind: 0, // Фиксированная цена
      limit: 1, // Лучший (самый дешёвый) ордер
    });

    if (orders.length === 0) {
      throw new Error('Нет доступных ордеров на продажу для этого NFT');
    }

    const order = orders[0]; // Берём первый (лучший) ордер
    console.log(`Лучшая цена: ${ethers.utils.formatEther(order.currentPrice)} ETH`);
    console.log(`Ордер ID: ${order.id}`);

    // Проверка баланса (опционально)
    const balance = await provider.getBalance(accountAddress);
    const requiredEth = order.currentPrice.add(await seaport._getGasFeeEstimate(order));
    if (balance.lt(requiredEth)) {
      throw new Error(`Недостаточно ETH: нужно ~${ethers.utils.formatEther(requiredEth)} ETH`);
    }

    // Выполнение покупки (fulfillOrder для Seaport)
    console.log('Выполнение покупки...');
    const transaction = await seaport.fulfillOrder({
      order,
      accountAddress,
    });

    console.log('Транзакция отправлена! Хэш:', transaction.txHash);
    console.log('Подробности:', transaction);

    // Ждём подтверждения
    const receipt = await provider.waitForTransaction(transaction.txHash);
    console.log('Транзакция подтверждена в блоке:', receipt.blockNumber);

  } catch (error) {
    console.error('Ошибка при покупке:', error.message);
  }
}

// Запуск скрипта
buyNft();


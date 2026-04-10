# Scalping_tradingBot_Forex
main source code 
//+------------------------------------------------------------------+
//|                                                      ProjectName |
//|                                      Copyright 2020, CompanyName |
//|                                       http://www.companyname.net |
//+------------------------------------------------------------------+

#property copyright "Copyright 2025, MetaQuotes Ltd."
#property link      "https://www.mql5.com"
#property version   "1.00"
#include <Trade/Trade.mqh>
CTrade         trade;
CPositionInfo  pos;
COrderInfo     ord;






input group "========== Trading Inputs =========="
input double       RiskPercent = 3; // Risk as % of Trading Capital
input int          Tppoints    = 200; // Take Profit (10 points = 1 pip)
input int          Slpoints    =  200; // Stoploss Points (10 points = 1 pip)
input int          TslTriggerPoints = 15; // Points in profit before Trailing SL is activated (10 points = 1 pip)
input int          TslPoints       = 10; // Trailing Stop Loss (10 points = 1 pip)
input              ENUM_TIMEFRAMES Timeframe = PERIOD_CURRENT; //Time frame to run
input int          InpMagic = 298347; //EA identification no
input string       TradeComment = "Scalping Robot";

enum StartHour { SH_Inactive=0,
                 SH_0100=1, SH_0200=2, SH_0300=3, SH_0400=4, SH_0500=5,
                 SH_0600=6, SH_0700=7, SH_0800=8, SH_0900=9, SH_1000=10,
                 SH_1100=11, SH_1200=12, SH_1300=13, SH_1400=14, SH_1500=15,
                 SH_1600=16, SH_1700=17, SH_1800=18, SH_1900=19, SH_2000=20,
                 SH_2100=21, SH_2200=22, SH_2300=23
               };


input StartHour SHInput=0; // Start Hour
enum EndHour  {EH_Inactive=0,
               EH_0100=1, EH_0200=2, EH_0300=3, EH_0400=4, EH_0500=5,
               EH_0600=6, EH_0700=7, EH_0800=8, EH_0900=9, EH_1000=10,
               EH_1100=11, EH_1200=12, EH_1300=13, EH_1400=14, EH_1500=15,
               EH_1600=16, EH_1700=17, EH_1800=18, EH_1900=19, EH_2000=20,
               EH_2100=21, EH_2200=22, EH_2300=23
              };

input EndHour EHInput=0; // End Hour

int SHChoice;
int EHChoice;
int BarsN = 3;
int ExpirationBars = 100;
int OrderDistPoints = 100;





//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
int OnInit()
  {
   trade.SetExpertMagicNumber(InpMagic);
   ChartSetInteger(0,CHART_SHOW_GRID,false);
   return(INIT_SUCCEEDED);
  }

//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
  {

  }

//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
void OnTick()
  {
    Trailstop();

   if(!IsNewBar())
      return;

   MqlDateTime time;
   TimeToStruct(TimeCurrent(),time);

   int Hournow = time.hour;

   SHChoice = SHInput;
   EHChoice = EHInput;

   if(Hournow<SHChoice)
     {
      CloseAllOrders();
      return;
     }
   if(Hournow>=EHChoice && EHChoice != 0)
     {
      CloseAllOrders();
      return;
     }

   int BuyTotal=0;
   int SellTotal=0;

   for(int i=PositionsTotal()-1; i>=0; i --)
     {
      pos.SelectByIndex(i);
      if(pos.PositionType() == POSITION_TYPE_BUY && pos.Symbol() == _Symbol && pos.Magic() == InpMagic)
         BuyTotal++;
      if(pos.PositionType() == POSITION_TYPE_SELL && pos.Symbol() == _Symbol && pos.Magic() == InpMagic)
         SellTotal++;
     }

   for(int i=OrdersTotal()-1; i>=0; i --)
     {
      ord.SelectByIndex(i);
      if(ord.OrderType() == ORDER_TYPE_BUY_STOP && ord.Symbol() == _Symbol && ord.Magic() == InpMagic)
         BuyTotal++;
      if(ord.OrderType() == ORDER_TYPE_SELL_STOP && ord.Symbol() == _Symbol && ord.Magic() == InpMagic)
         SellTotal++;
     }
   if(BuyTotal <= 0)
     {
      double high = findHigh();
      if(high > 0)
        {
         SendBuyOrder(high);
        }
     }

   if(SellTotal <= 0)
     {
      double low = findLow();
      if(low > 0)
        {
         SendSellOrder(low);
        }
     }

  }

//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
double findHigh()
  {
   double highestHigh = 0;
   for(int i = 0; i < 200; i++)
     {
      double high = iHigh(_Symbol, Timeframe,i);
      if(i > BarsN && iHighest(_Symbol, Timeframe,MODE_HIGH,BarsN*2+1,i-BarsN) == i)
        {
         if(high > highestHigh)
           {
            return high;
           }
        }

      highestHigh = MathMax(high,highestHigh);
     }

   return -1;
  }

//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
double findLow()
  {
   double lowestLow = DBL_MAX;
   for(int i = 0; i < 200; i++)
     {
      double low = iLow(_Symbol, Timeframe, i);
      if(i > BarsN && iLowest(_Symbol, Timeframe,MODE_LOW,BarsN*2+1,i-BarsN) == i)
        {
         if(low < lowestLow)
           {
            return low;
           }
        }

      lowestLow = MathMin(low, lowestLow);
     }

   return -1;
  }



//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
bool IsNewBar()
  {
   static datetime previousTime = 0;
   datetime currentTime = iTime(_Symbol, Timeframe,0);
   if(previousTime != currentTime)
     {
      previousTime=currentTime;
      return true;
     }

   return false;
  }
//+------------------------------------------------------------------+
void SendBuyOrder(double entry)
  {

   double ask = SymbolInfoDouble(_Symbol,SYMBOL_ASK);
   if(ask > entry - OrderDistPoints * _Point)
      return;

   double tp = entry + Tppoints * _Point;
   double sl = entry - Slpoints * _Point;

   double lots = 0.01;
   if(RiskPercent > 0)
      lots = calcLots(entry-sl);
   datetime expiration = iTime(_Symbol, Timeframe, 0) + ExpirationBars * PeriodSeconds(Timeframe);
   trade. BuyStop(lots, entry,_Symbol, sl,tp, ORDER_TIME_SPECIFIED, expiration);

  }

//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
void SendSellOrder(double entry)
  {
   double bid = SymbolInfoDouble(_Symbol,SYMBOL_BID);
   if(bid < entry + OrderDistPoints * _Point)
      return;

   double tp = entry - Tppoints * _Point;
   double sl = entry + Slpoints * _Point;

   double lots = 0.01;
   if(RiskPercent > 0)
      lots = calcLots(sl-entry);
   datetime expiration = iTime(_Symbol, Timeframe, 0) + ExpirationBars * PeriodSeconds(Timeframe);

   trade.SellStop(lots, entry,_Symbol, sl, tp, ORDER_TIME_SPECIFIED,expiration);

  }
//+------------------------------------------------------------------+
//|                                                                  |
//+------------------------------------------------------------------+
double calcLots(double slPoints)
  {
   double risk = AccountInfoDouble(ACCOUNT_BALANCE)* RiskPercent / 100;

   double ticksize = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
   double tickvalue = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
   double lotstep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);
   double minvolume=SymbolInfoDouble(Symbol(),SYMBOL_VOLUME_MIN);
   double maxvolume=SymbolInfoDouble(Symbol(),SYMBOL_VOLUME_MAX);
   double volumelimit = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_LIMIT);

   double moneyPerLotstep = slPoints / ticksize*tickvalue * lotstep;
   double lots = MathFloor(risk / moneyPerLotstep)* lotstep;


   if(volumelimit != 0)
      lots = MathMin(lots, volumelimit);
   if(maxvolume != 0)
      lots = MathMin(lots, SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX));
   if(minvolume != 0)
      lots = MathMax(lots, SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN));
   lots = NormalizeDouble(lots,2);

   return lots;
  }
//+------------------------------------------------------------------+
void CloseAllOrders()
  {

   for(int i=OrdersTotal()-1;i>=0;i --)
     {
      ord.SelectByIndex(i);
      ulong ticket = ord. Ticket();
      if(ord.Symbol() == _Symbol && ord.Magic() ==InpMagic)
        {
         trade.OrderDelete(ticket);
        }
     }
  }
//+------------------------------------------------------------------+
void Trailstop()
  {


   double sl = 0;
   double tp = 0;

   double ask = SymbolInfoDouble(_Symbol,SYMBOL_ASK);
   double bid = SymbolInfoDouble(_Symbol,SYMBOL_BID);
   for(int i = PositionsTotal()-1; i>=0; i --)
     {
      if(pos.SelectByIndex(i))
        {
         ulong ticket = pos. Ticket();


         if(pos.Magic() == InpMagic && pos.Symbol() == _Symbol)
           {

            if(pos.PositionType() == POSITION_TYPE_BUY)
              {
               if(bid-pos.PriceOpen()>TslTriggerPoints * _Point)
                 {
                  tp = pos.TakeProfit();
                  sl = bid - (TslPoints * _Point);
                  
                  if(sl > pos.StopLoss() && sl != 0)
                    {
                     trade.PositionModify(ticket,sl,tp);

                    }
                 }
              }

            else
               if(pos.PositionType() == POSITION_TYPE_SELL)
                 {
                  if(ask+(TslTriggerPoints* _Point)<pos.PriceOpen())
                    {
                     tp = pos.TakeProfit();
                     sl = ask + (TslPoints * _Point);
                     if(sl < pos.StopLoss() && sl != 0)
                       {
                        trade.PositionModify(ticket,sl,tp);

                       }
                    }
                 }


           }
        }
     }
  }
//+------------------------------------------------------------------+

//+------------------------------------------------------------------+

//+------------------------------------------------------------------+

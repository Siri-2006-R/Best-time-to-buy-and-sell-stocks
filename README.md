# Best-time-to-buy-and-sell-stocks
class Solution(object):     def maxProfit(self, prices):         mn,profit=float('inf'),0         for p in prices:             if p&lt;mn: mn=p             elif p-mn>profit: profit=p-mn         return profit         

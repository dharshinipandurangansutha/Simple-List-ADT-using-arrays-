class ListADT(object):

    def __init__(self):
        self.data = []

    def insert(self, item):
        # insert at end
        self.data.append(item)
        print "Inserted:", item

    def delete(self, item):
        # delete only if item exists
        if item in self.data:
            self.data.remove(item)
            print "Deleted:", item
        else:
            print "Item not found"

    def display(self):
        # show the list
        print "List:", self.data


# ---------------- Main Program ----------------
lst = ListADT()
lst.insert(10)
lst.insert(20)
lst.insert(30)
lst.display()
lst.delete(20)
lst.display()
lst.delete(50)   # item not in list

📌 Output example
Inserted: 10
Inserted: 20
Inserted: 30
List: [10, 20, 30]
Deleted: 20
List: [10, 30]
Item not found

# Simple-List-ADT-using-arrays-
Practical program 

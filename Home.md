#include <iostream>
#include <list>
#include <cmath>
using namespace std;
 
template<class K, class V>
class Node
{
    public:
    Node(void) = default;
    Node(const K key, const V value);
    K key;
    V value;
};
 
template<class K, class V>
Node<K, V>::Node(const K key, const V value) : key(key), value(value) {}
 
template<class K, class V>
class HashTable
{
    public:
    explicit HashTable(const size_t capacity);
    size_t hash(const K key) const;
    void addValue(const K key, const V value);
    bool findNode(const K key, const V value) const;
    void deleteNode(const K key, const V value);
    ~HashTable(void);
    private:
    size_t capacity;
    list<Node<K, V>>* arr;
};
 
template<class K, class V>
HashTable<K, V>::HashTable(const size_t capacity) : capacity(capacity), arr(new list<Node<K, V>>[capacity]) {}
 
template<class K, class V>
size_t HashTable<K, V>::hash(const K key) const 
{
    return capacity * fmod(key * 0.618033, 1);
}
 
template<class K, class V>
void HashTable<K, V>::addValue(const K key, const V value)
{
    size_t h = hash(key);
    this->arr[h].emplace_back(key, value);
}
 
template<class K, class V>
bool HashTable<K, V>::findNode(const K key, const V value) const
{
    size_t h = hash(key);
    for(auto i = arr[h].begin(); i != arr[h].end(); ++i)
    {
        if(i->value == value) return true;
    }
    return false;
}
 
template<class K, class V>
void HashTable<K, V>::deleteNode(const K key, const V value) 
{
    size_t h = hash(key);
    for(auto i = arr[h].begin(); i != arr[h].end(); ++i)
    {
        if(i->value == value) 
        {
            arr[h].erase(i);
            return;
        }
    }
}
 
 
template<class K, class V>
HashTable<K, V>::~HashTable() 
{
    if(this->arr) 
    {
        delete[] arr;
        arr = nullptr;
    }
}
 
 
int main(void)
{
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    
    setlocale(0, "rus");
 
    HashTable<int, int>table(20);
    table.addValue(1, 69);
    table.addValue(2, 69);
    table.addValue(3, 69);
    cout << boolalpha << table.findNode(1, 69) << endl;
    cout << boolalpha << table.findNode(2, 69) << endl;
    cout << boolalpha << table.findNode(3, 69) << endl;
    cout << boolalpha << table.findNode(4, 69) << endl;
    
    cout << endl;
    table.deleteNode(3, 69);
    
    cout << boolalpha << table.findNode(3, 69) << endl;
    
    cin.get();
    return EXIT_SUCCESS;
}

